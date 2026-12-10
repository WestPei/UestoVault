# EMCU 服务后端说明（状态机 / 数据流 / 封存 / 打包 / 上传）

面向维护和评审，说明 EMCU 外部系统服务如何按“上电—起飞—飞行—落地—封存—打包—上传”这条链路工作。文中所有结论都能对应到 `lib/emcu_daemon/` 下的具体函数。

## 目录

- [EMCU 服务后端说明（状态机 / 数据流 / 封存 / 打包 / 上传）](#emcu-服务后端说明状态机--数据流--封存--打包--上传)
  - [目录](#目录)
  - [0. 范围](#0-范围)
  - [1. 服务概览](#1-服务概览)
    - [1.1 常驻线程](#11-常驻线程)
    - [1.2 与一个完整航段的对应](#12-与一个完整航段的对应)
    - [1.3 主流程（阶段图）](#13-主流程阶段图)
    - [1.4 线程拓扑](#14-线程拓扑)
  - [2. 状态机](#2-状态机)
    - [2.1 输入与状态](#21-输入与状态)
    - [2.2 状态转移](#22-状态转移)
    - [2.3 航段与任务执行时序（帧结构图）](#23-航段与任务执行时序帧结构图)
    - [2.4 落地链路时序](#24-落地链路时序)
    - [2.5 简化后的边界情况](#25-简化后的边界情况)
      - [2.5.1 异常掉电](#251-异常掉电)
      - [2.5.2 窗口缩小](#252-窗口缩小)
      - [2.5.3 代码里还保留的几个小边界](#253-代码里还保留的几个小边界)
  - [3. 启动时的遗留数据处理](#3-启动时的遗留数据处理)
    - [3.1 启动顺序（严格按序）](#31-启动顺序严格按序)
    - [3.2 三种遗留现场](#32-三种遗留现场)
    - [3.3 上电恢复流程（图）](#33-上电恢复流程图)
  - [4. 数据流向](#4-数据流向)
    - [4.1 采集什么、什么时候采集](#41-采集什么什么时候采集)
    - [4.2 存储位置与格式](#42-存储位置与格式)
    - [4.3 封存（seal）](#43-封存seal)
    - [4.4 打包（package）](#44-打包package)
    - [4.5 上传（upload）](#45-上传upload)
    - [4.6 全链路](#46-全链路)
  - [5. 参数与超时](#5-参数与超时)
  - [6. 已知限制](#6-已知限制)

---

## 0. 范围

| 文件 | 职责 |
| --- | --- |
| `lib/emcu_daemon/emcu_daemon.c` | 进程入口、配置加载、线程创建 |
| `lib/emcu_daemon/emcu_state.c` | 状态机、命令下发、启动遗留处理 |
| `lib/emcu_daemon/emcu_landing.c` | 落地日志拉取 |
| `lib/emcu_daemon/emcu_store.c` | 记录追加、地面裁剪、封存、打包 |
| `lib/emcu_daemon/emcu_upload.c` | 5G 上传 |
| `lib/emcu_daemon/emcu_sys.c` | 带超时的 shell 命令执行 |
| `include/internal/emcu_daemon.h` | 以上模块的公共类型、路径、参数 |

不在本文范围：ICD 报文编解码（`emcu_icd/`）、WEB 状态表与推送（`emcu_status*.c`、`emcu_push.c`、`emcu_ipc*.c`）、时间同步与配置发现的报文细节（`emcu_sched.c` 只按“何时写文件”引用）。这些部分与状态机之间只通过 `g_emcu`（设备上下文）和记录文件交互。

---

## 1. 服务概览

`emcu_run` 进程由 `usr-emcu.service` 拉起，前台运行 `emcu_daemon_main()`。它与 `data_daemon` 没有共享内存、没有互相调用，唯一的耦合是离散量推送通道：WOW/ENG1/NSG/ENG2 的 GPIO 由 start 进程独占申请，`data_daemon` 每秒通过 `/tmp/emcu_disc.sock` 把四个值推给本服务（`emcu_notify.c` → `emcu_disc.c`）。

### 1.1 常驻线程

| 线程名 | 入口 | 节奏 | 说明 |
| --- | --- | --- | --- |
| （main） | `emcu_state_monitor()` | 1 s | 航段状态机；唯一的状态/命令写入者 |
| emcu-serve | `emcu_client_serve()` | 事件驱动 | UDP 收发，0x3900 报告带到达时间戳入环形缓冲 |
| emcu-poll | `emcu_collect_poll_task()` | 严格 1 s | 排空 0x3900 → 写报告记录 → 发布状态快照 |
| emcu-store | `emcu_store_task()` | 1 s 轮询 | 执行封存与地面裁剪（两者都会动 live 树，必须串行） |
| emcu-package | `emcu_package_task()` | 1 s 轮询 | 把已封存段打包成 `.enc` |
| emcu-ctrl | `emcu_collect_control_task()` | 1 s | 时间同步、配置发现（可阻塞） |
| emcu-stts | `emcu_collect_status_task()` | 2 s/设备 + 20 s 轮间 | 0x1508 / 0x1502 轮询 |
| emcu-upload | `emcu_upload_task()` | 1 s 轮询 | 独立上传，无命令、无完成标志 |
| emcu-disc | `emcu_disc_task()` | 阻塞收包 | 接收离散量推送 |
| emcu-ipc / emcu-push / emcu-test | — | — | WEB sysapi、状态推送、地面功能测试 |

设计原则：**主线程只做判断和下发命令，任何会阻塞的动作都交给工作线程**。`landing` / `store` / `package` 三个工作线程各有一个命令 + 完成标志（`g_emcu.ctl`）和一个单调时钟心跳（`worker_beat_s[]`）。

### 1.2 与一个完整航段的对应

| 阶段 | 状态 | 服务做什么 | 数据写到哪里 |
| --- | --- | --- | --- |
| 上电恢复 | `INIT`（线程启动前） | `emcu_data` 有数据则同步封存成一个 `recovered` 段 | `emcu_flight/<tail>_<恢复时刻>/` |
| 地面待机 | `GROUND` | 等离散量明确；每 60 s 滚动裁剪一次 | live 树，只保留最近 `pre_takeoff_s`（默认 300 s） |
| 起飞 | `INFLIGHT` | 任一路离散量失效：`id++`、`takeoff_ts`，各设备 `sync_done = 0` | live 树继续追加 |
| 飞行中 | `INFLIGHT` | 0x3900 每秒写入；状态轮询按 62 s 一轮持续 | live 树 |
| 落地 | `LANDED` | 四路同时有效：拉起 landing 线程拉日志，然后等 `post_landing_s`（默认 60 s） | live 树（日志也进 live 树） |
| 落地后窗口结束 | `LANDED` | 封存：live 树整体搬成一个航段目录，live 树重建为空 | `emcu_flight/<tail>_<落地时间>/` |
| 封存成功 | `LANDED` | 触发打包；`land_done && 已封存` 即可切阶段 | `emcu_archive/untreated/<段名>.enc` |
| 打包 / 上传 | 与阶段无关 | package 后台打包；upload 在 5G 可用时上传 | `untreated/` → `done/` |

### 1.3 主流程（阶段图）

```mermaid
flowchart TD
    P["上电 / usr-emcu.service"] --> I["emcu_store_init<br/>建 live 树 + 清理 stage 临时文件"]
    I --> S["emcu_state_init<br/>state=INIT，cmd_package=1"]
    S --> R{"emcu_data 有数据?<br/>（上次掉电遗留）"}
    R -- 有 --> RC["emcu_state_recover_leftovers<br/>同步封存，recovered=1<br/>段名取恢复时刻"]
    R -- 无 --> T{"四路离散量可判定?"}
    RC --> T
    T -- "四路 VALID（地面）" --> G["GROUND<br/>每 60 s 滚动裁剪 300 s"]
    T -- "任一路 INVALID（上电即空中）" --> F["INFLIGHT<br/>id++、takeoff_ts=now"]
    G -- "任一路 INVALID（起飞）" --> F
    F -- "四路 VALID（落地）" --> L["LANDED<br/>landing_ts、land_gen++、cmd_land=1"]
    L -- "landing/封存未完成又起飞" --> W["s_takeoff_pending=1<br/>保持 LANDED 走完封存"]
    W --> SE
    L -- "land_done 且 post 窗口结束" --> SE["cmd_seal → store 封存<br/>段目录 + 附件 + flight.info"]
    SE -- "seal_ok=1（失败按 15→300 s 退避重试）" --> CK["service_seal_result：置已封存<br/>同时 cmd_package=1"]
    CK --> PK["package 线程：tar + openssl<br/>→ untreated/*.enc"]
    CK --> D{"land_done 且已封存"}
    D -- "有挂起起飞" --> F
    D -- "无" --> G
    PK -.->|"后台继续，主线程不等待"| N["upload：5G 可用即上传，与阶段无关"]
```

### 1.4 线程拓扑

```mermaid
graph TD
    A[usr-emcu.service] --> B[emcu_run / main]
    B --> C[emcu_daemon_main]
    C --> D["配置装载 + store_init + status_init + state_init + 遗留恢复"]
    D --> E{{"11 类常驻线程"}}
    E --> F["emcu-serve × dev_cnt<br/>UDP 收发 / 报告入环"]
    E --> G["emcu-poll<br/>1 s drain + 快照发布"]
    E --> G1["emcu-store<br/>封存 + 地面裁剪（串行）"]
    E --> G2["emcu-package<br/>tar + openssl"]
    E --> H["emcu-ctrl<br/>对时 + 配置发现"]
    E --> I["emcu-stts<br/>2 s/设备状态轮询"]
    E --> J["emcu-upload<br/>5G 回传（无命令）"]
    E --> K["emcu-ipc / emcu-push / emcu-test<br/>（非本文范围）"]
    E --> L["emcu-disc<br/>离散量接收"]
    C --> O["主线程 emcu_state_monitor<br/>唯一写 state / ctl.cmd_*"]
    O -.->|"落地事件"| P["landing 线程（临时）<br/>日志增量拉取"]
    O -.->|"cmd_seal / cmd_trim"| G1
    O -.->|"cmd_package"| G2
    Q[data_daemon<br/>emcu_disc_notify 1 Hz] --> L
    R[EMCU 设备] <--> F
    F -->|"0x3900 报告"| G
    G -->|"REPORT"| S[(live 记录<br/>data2 + data3)]
    H -->|"CONFIG"| S
    I -->|"SPU / EMCUSTATUS"| S
    P -->|"LOGSTATUS / LOGDATA"| S
    G1 -->|"封存搬移"| SEG[(emcu_flight/段)]
    SEG --> G2
    G2 -->|"untreated/*.enc"| J
    J -->|"sftp"| T[地面服务器]
```

---

## 2. 状态机

### 2.1 输入与状态

输入只有四路离散量（`EMCU_DISC_NUM = 4`，顺序 WOW、ENG1、NSG、ENG2）。每路各自做 10 个样本的去抖（`EMCU_DISC_DEBOUNCE_NUM = 10`），推送周期 1 s，所以上电后约 10 s 才能得到确定状态。没有收到过任何推送时保持 UNKNOWN，状态机停在 INIT 并每 300 s 打一条告警（`EMCU_INIT_WARN_S`）。

- 四路全部 VALID：判定为地面
- 任意一路 INVALID：判定为空中

状态只有四个：`EMCU_ST_INIT`、`EMCU_ST_GROUND`、`EMCU_ST_INFLIGHT`、`EMCU_ST_LANDED`。

### 2.2 状态转移

|     | 迁移                  | 触发条件（主线程判定）                              | 主线程动作                                                                                  |
| --- | ------------------- | ---------------------------------------- | -------------------------------------------------------------------------------------- |
| 0a  | `INIT → GROUND`     | 四路去抖后全 VALID                             | `enter_ground()`：清 `cmd_land` / `land_done` / 已封存 / 挂起起飞                               |
| 0b  | `INIT → INFLIGHT`   | 任一路去抖后 INVALID                           | `enter_inflight()`：`id++`、`takeoff_ts=now`、各设备 `sync_done=0`                           |
| 1   | `GROUND → INFLIGHT` | 任一路 INVALID（起飞）                          | 同 0b（**不**重跑配置发现，由首报/重连武装）                                                             |
| 2   | `INFLIGHT → LANDED` | 四路全 VALID（落地）                            | `enter_landed()`：`landing_ts`、`landing_mono_ts`、`land_gen++`、`cmd_land=1`、起 landing 线程 |
| 3   | `LANDED → LANDED`   | 连续落地流程中又起飞                               | 只置 `s_takeoff_pending=1`，状态不变                                                          |
| 4   | `LANDED → INFLIGHT` | `land_done && 已封存 && s_takeoff_pending`  | `enter_inflight()`（新航段从封存完成时刻开始）                                                       |
| 5   | `LANDED → GROUND`   | `land_done && 已封存 && !s_takeoff_pending` | `enter_ground()`                                                                       |
| —   | 中止起飞                | LANDED 下重新看到四路 VALID                     | 清 `s_takeoff_pending`，按正常封存链结束                                                         |

```mermaid
stateDiagram-v2
    [*] --> INIT: 进程启动
    INIT --> GROUND: 四路去抖全 VALID
    INIT --> INFLIGHT: 任一路 INVALID（上电即空中）<br/>id++、takeoff_ts=now
    GROUND --> INFLIGHT: 任一路 INVALID（起飞）<br/>id++、各设备 sync_done=0
    INFLIGHT --> LANDED: 四路全 VALID<br/>landing_ts、land_gen++、cmd_land=1
    LANDED --> LANDED: landing/封存中又起飞<br/>s_takeoff_pending=1
    LANDED --> INFLIGHT: land_done && 已封存<br/>&& 有挂起起飞
    LANDED --> GROUND: land_done && 已封存<br/>&& 无挂起起飞
```

进入各状态的动作（`enter_ground()` / `enter_inflight()` / `enter_landed()`）：

- **GROUND**：清 `cmd_land`、`land_done`，清“已封存”标志和挂起起飞标志。
- **INFLIGHT**：`session.id++`，记 `takeoff_ts`，清落地/封存时间戳，所有设备 `sync_done = 0`。配置发现**不**在这里重跑，由“首次上报/重连”事件触发。
- **LANDED**：记 `landing_ts` 和单调时钟 `landing_mono_ts`，`land_gen++`，置 `cmd_land = 1`，拉起 landing 线程。

### 2.3 航段与任务执行时序（帧结构图）

横轴是时间，纵向每条泳道是一类动作。纵线位置表示“进入该阶段”，**列宽不代表实际时长**（地面可能几十分钟，飞行几十分钟到几小时，落地后固定 60 s）。图例：`#` 表示该泳道在工作，`=` 表示在等待时间窗口，`.` 表示空闲。

```text
                      | POWER-UP/GROUND | INFLIGHT        | LANDED (+60 s)  | GROUND          |
                      |-----------------|-----------------|-----------------|-----------------|
disc (1 Hz push)      | 1111            | any bit = 0     | 1111            | 1111            |
rec 0x3900 (1 Hz)     ########################################################################|
trim tick (60 s)      | # . # . # . # . | . . . . . . . . | . . . . . . . . | # . # . # . # . |
landing thread        | . . . . . . . . | . . . . . . . . | ######          | . . . . . . . . |
post window 60 s      | . . . . . . . . | . . . . . . . . | = = = = = = = = | . . . . . . . . |
seal (store)          | . . . . . . . . | . . . . . . . . | . . . . ########| . . . . . . . . |
package (tar)         | ##### boot drain| . . . . . . . . | . . . . ########| #####           |
upload (5G up)        ########################################################################|
```

说明：

- `rec 0x3900` 和 `upload` 是**全程常开**的，不受航段门控。记录文件从进程启动就存在，上传线程只要 5G 可用就清 `untreated/`。
- `disc` 行的 `1111` 表示四路都是 VALID（地面）；`any bit = 0` 表示至少一路无效（空中）。
- `trim` 只在 GROUND 执行，进入地面约 60 s 后第一次触发，之后每 60 s 一次；INFLIGHT 与 LANDED 都不裁剪（落地后那 60 s 的记录属于本航段）。
- `landing` 从 `enter_landed()` 起跑，每设备 1 s，走完才置 `land_done`。
- `post window` 是落地后的固定等待，从 `landing_mono_ts` 起算 60 s，与 landing 线程并行。
- `seal` 在 `land_done` 且 60 s 窗口结束后执行，耗时取决于附件命令（复制/设备信息读取，各 60 s / 120 s 预算）。
- `package` 在启动时先清一次积压（`emcu_state_init()` 里预置 `cmd_package = 1`），之后每次封存成功再触发；它与 `seal` 不会重叠，因为封存期间 `cmd_seal` 为 1，package 线程主动跳过。
- 封存完成即航段结束，`package` 和 `upload` 继续在后台跑，主线程不必等它们就能进入下一个航段。

### 2.4 落地链路时序

封存前后的动作全部通过 `g_emcu.ctl` 的命令位和完成位在线程之间传递，主线程从不阻塞。下面的时序图对应一次完整落地；时间轴不是等比例的。

```mermaid
sequenceDiagram
    autonumber
    participant M as 主线程
    participant D as emcu-disc
    participant L as landing 线程
    participant R as 记录层（store.c）
    participant ST as emcu-store
    participant PK as emcu-package
    participant U as emcu-upload

    D-->>M: 每秒 DISC wow eng1 nsg eng2
    Note over M: INFLIGHT 收到四路 VALID → enter_landed()<br/>landing_ts、land_gen++、cmd_land=1、land_done=0
    M->>L: emcu_landing_start()
    Note over R: poll / ctrl / stts 继续跑，落地不暂停采集
    L->>L: sleep(1)，等最后一条 0x3900 报告落盘
    loop 每个 report_seen 的设备（EMCU + 已发现 SPU）
        L->>R: 0x1507 日志状态 → log_status.dat
        L->>R: 0x1505 增量拉日志 → log_data.dat（≤32 条/请求）
        L->>L: sleep(1) 让出事务槽
    end
    L->>M: dev[].log_quality + land_done=1
    Note over M: 等 post_landing_s（默认 60 s）<br/>期间记录继续写 live 树，属于本航段
    M->>ST: cmd_seal=1（seal_gen++）
    ST->>ST: 建段目录 → freeze 搬 live 树 → 重建空树
    ST->>ST: bsp.log / device.data / alarm_history → flight.info
    ST->>M: seal_ok=1、seal_done=1、seal_name
    M->>PK: cmd_package=1（package_gen++）
    Note over M: 不等打包：land_done && 已封存即可切阶段
    PK->>PK: tar → openssl → fsync → rename .enc → 镜像 cp → 删段
    PK->>M: package_done=1
    Note over U: 5G 可用即扫 untreated/，与航段无关
    U->>U: curl sftp + 校验 → 移入 done/
    M->>M: land_done && 已封存 → enter_ground() / enter_inflight()
```

对应的字段含义：

| 字段 | 写入者 | 含义 |
| --- | --- | --- |
| `cmd_land` / `land_done` | main / landing | 拉起落地日志拉取，以及拉取完成 |
| `land_gen` | main | 落地代次，用于丢弃过期的 landing 结果 |
| `cmd_seal` / `seal_done` / `seal_ok` / `seal_name` | main / store | 封存命令与结果（段名） |
| `seal_gen` | main | 封存代次，旧结果直接丢弃 |
| `freeze` | store | 封存临界区，置位期间记录追加直接返回 |
| `cmd_trim` | main | 地面裁剪命令（store 线程执行完自行清零） |
| `cmd_package` / `package_done` / `package_gen` | main / package | 打包命令与完成，代次用于合并多次封存 |

工作线程每轮都会刷新自己的心跳（`worker_beat_s[]`，单调时钟秒）。主线程据此判断停滞：封存卡住超过 `EMCU_SEAL_STALL_S`（900 s）就回收命令并重试，其它命令卡住超过 `EMCU_WORKER_STALL_S` 只打一条 ERR。

### 2.5 简化后的边界情况

代码里真正保留的边界只有两大类，其余都是“失败就重试、重试就退避”的通用处理。

#### 2.5.1 异常掉电

不做运行时判断，也不做阶段恢复。掉电后的处理全部集中在启动阶段（见第 3 章）。运行时唯一相关的事实是：live 树里的数据永远只属于“当前这个还没封存的航段”，封存成功之前文件不会被覆盖。

#### 2.5.2 窗口缩小

原来“精确窗口过滤”（`session.window_start_ts` / `window_end_ts` 两个字段仍保留但**未使用**）被替换成两个固定动作：

1. **地面滚动裁剪**：GROUND 状态下每 60 s 给 store 线程发一次 `cmd_trim`，把 REPORT / SPU / USBOU / EMCUSTATUS 四类记录过滤成 `[now - pre_takeoff_s, now]`。所以起飞时刻 live 树里最多是最近 300 s 的地面数据（含最多一个裁剪周期的余量）。上电时间短于 300 s 时，数据自然从上电时刻开始。
2. **落地后固定窗口**：落地后先收集 `post_landing_s`（60 s），然后才封存。这 60 s 的记录算在本航段内。

代价是起飞前窗口里可能残留上一段地面/上次落地的少量记录，这是有意的取舍；`flight.info` 里的 `takeoffTime` / `landingTime` 足以让地面侧区分。

#### 2.5.3 代码里还保留的几个小边界

| 情况 | 处理 | 代码 |
| --- | --- | --- |
| 落地流程没走完就起飞 | 保持 LANDED，置 `s_takeoff_pending`，把 landing → post → seal 走完，再直接进 INFLIGHT；期间记录归上一航段（重叠接受） | `emcu_state_monitor()` + `state_tasks_tick()` |
| 起飞后又回到地面（中止） | 清 `s_takeoff_pending`，按正常封存链结束回 GROUND | 同上 |
| 封存失败 | live 记录不动；按 15/30/60/120/240/300 s 退避重试，仍停留在 LANDED | `service_seal_result()` |
| 封存卡死（挂载卡住等） | 心跳超过 `EMCU_SEAL_STALL_S`（900 s）回收命令，`seal_gen++` 让迟到结果作废，再按退避重试 | `seal_tick()` |
| 任一工作线程长时间无进展 | 每 900 s 打一条 ERR，不清命令、不重启线程 | `worker_stall_check()` |
| 打包失败 | 段目录保留，退避 15…300 s 重试 | `emcu_package_task()` |
| 打包中途掉电 | `.enc` 只在 tar + openssl 都成功后才出现，所以不会上传半成品；`.enc` 已存在则只删段目录 | `package_one_segment()` |
| 完全没有任何离散量推送 | INIT 期间每 300 s 告警一次，而不是静默等待 | `emcu_state_monitor()` |
| 命令与结果错配 | `seal_gen` / `package_gen` / `land_gen` 三代计数器，旧结果直接丢弃 | 各工作线程 |

---

## 3. 启动时的遗留数据处理

### 3.1 启动顺序（严格按序）

`emcu_daemon_main()` 的顺序是刻意的：

1. `emcu_store_init()`
   - 检查 `/mnt/data2`、`/mnt/data3` 可写，结果记在 `s_primary_disk_ready` / `s_mirror_disk_ready`（**只在此时检查一次**）。
   - 建 live 树：`emcu_data/dev<N>/{report,spu,usbou,config,logstatus}` 加 7 个记录文件，两盘都建（幂等）。
   - 建 `emcu_flight`、`emcu_archive/{untreated,done}`。
   - 删除上次打包残留的 `.emcu_stage.tar.gz` / `.emcu_stage.part`（这两个名字不含 `enc`，本来就不会被上传）。
2. `emcu_status_init()`
3. `emcu_state_init()`
   - `state = INIT`，清空 `ctl`，心跳全部置为当前时间（避免启动瞬间误判停滞）。
   - **`cmd_package = 1`**：一启动就让 package 线程清一次 `emcu_flight` 里的积压。
4. `emcu_state_recover_leftovers()`：遗留 live 数据同步封存（见 3.2）。这一步必须在工作线程启动之前完成，否则新记录会混进遗留数据，而且此时没有 1 s tick 需要保护，同步做最省事。
5. `create_udp_clients()`
6. 拉起 11 类线程
7. 主线程进入 `emcu_state_monitor()` 循环

### 3.2 三种遗留现场

不需要任何标记文件，两个目录的状态就能说明问题。

| 掉电时刻 | 磁盘现场 | 启动后的处理 |
| --- | --- | --- |
| 正常记录中（飞行或地面） | `emcu_data` 非空 | `emcu_store_has_live_data()` 为真 → 同步封存成一个独立段；`recovered = 1`，`takeoff_ts = 0`（未知），`landing_ts = 恢复时刻`；段名仍用 `<tail>_<时间>` 格式 |
| 封存过程中（搬文件 / 写附件） | `emcu_data` 大概率为空，`emcu_flight` 已有一个段（可能缺附件或 `flight.info`） | 不再封存；由启动时排队的打包命令把这个段直接打包，缺附件只打告警 |
| 打包过程中 | `emcu_flight` 有段；`untreated` 里可能有 `.enc`、也可能只有 `.emcu_stage.*` | `.enc` 已存在：只删段目录；`.enc` 不存在：重新打包；stage 文件在 `emcu_store_init()` 已删除 |

补充说明：

- 封存搬到一半掉电（data2 搬完、data3 没搬完）时，`emcu_data` 已为空，所以不会重复封存；打包只读 data2 的段目录，镜像段目录会随段一起删除，不会产生两个不一致的包。
- 启动封存**失败**（例如 data2 没挂上）时只打 ERR 并保留 live 记录，这些记录会在下一次封存时并入那个航段，不会丢失。
- 恢复完成后状态机从 INIT 开始，上电就等于开始一个新航段，**不重建掉电前的阶段**。IO 上的体现是：`flight.info` 里 `recovered=1`、`takeoffTime=0`、`landingTime` 是恢复时刻。
- 上传线程与本流程无关：它在 5G 可用时随时清 `untreated/`，所以掉电前没传完的包不需要等这次恢复。

### 3.3 上电恢复流程（图）

```mermaid
flowchart TD
    A["上电：工作线程尚未启动"] --> B{"emcu_store_has_live_data()<br/>data2 的 live 树有数据?"}
    B -- 否 --> Z["不做恢复<br/>state=INIT 正常轮转"]
    B -- 是 --> C["session.recovered=1<br/>takeoff_ts=0、landing_ts=恢复时刻"]
    C --> D["同步 emcu_store_seal()<br/>建段 → 搬 live 树 → 重建空树 → 附件"]
    D -- 失败 --> E["保留 live 记录<br/>下次封存时并入该航段"]
    E --> Z
    D -- 成功 --> F["得到 recovered 段<br/>flight.info 写 recovered=1"]
    F --> G["cmd_package 已在 state_init 置 1<br/>启动后打包 emcu_flight 全部遗留段"]
    G --> Z
```

> 为什么同步做：这是唯一“没有 1 s 节拍、也没有新记录写入者”的时刻，能保证遗留数据和新航段不混；代价是开机多几秒（每条附件命令都有 60 s / 120 s 预算兜底）。

---

## 4. 数据流向

### 4.1 采集什么、什么时候采集

| 记录 | 来源 | 写入者 | 时机 | 文件 |
| --- | --- | --- | --- | --- |
| 周期报告 | EMCU 主动上报 0x3900（1 条/s） | emcu-poll | 每秒排空一次，写**到达时间戳** | `report/emcu_report.dat` |
| EMCU 状态 | 查询 0x1508 | emcu-stts | 每轮 1 次（一轮约 62 s） | `report/emcu_status.dat` |
| SPU 状态 | 查询 0x1502 | emcu-stts | 每个 SPU 地址每轮 1 次，2 s 一个槽 | `spu/spu_status.dat` |
| 配置信息 | 查询 0x1504 | emcu-ctrl | 首次上报后 60 s 起，每秒查一个地址，走完 EMCU + 1..max_spu_addr | `config/config_info.dat` |
| 日志状态 | 查询 0x1507 | landing | 每次落地，每设备 1 次 | `logstatus/log_status.dat` |
| 日志数据 | 查询 0x1505 | landing | 每次落地，增量拉取，最多 32 条/请求 | `logstatus/log_data.dat` |
| USBOU 状态 | — | — | 本版本不单独写文件，USBOU 状态包含在 0x1502 响应里 | `usbou/usbou_status.dat`（文件存在但为空） |

几点约定：

- **不按航段开关记录**。进程一启动记录文件就存在并开始追加，状态机不控制“开始/停止采集”。
- 轮询类数据（状态、配置）有前置条件：设备必须已经上报过（`dev->report_seen`），否则完全跳过，避免对着没上电的设备反复超时。
- 落地日志是增量的：`/mnt/software/emcu_log_idx.cfg` 按 `(地址, 序列号, 已拉到的编号)` 记录进度；`diff == 0` 跳过，`0 < diff ≤ 环容量` 只拉新增部分，环回绕或设备更换则拉整个窗口。**只有完整拉完才推进记录**，拉取失败下次落地重拉同一区间。
- 落地日志最多 32 条/请求，`LOG_DATA` 长度按 16 字节/条推算条数。

### 4.2 存储位置与格式

```text
/mnt/data2/emcu_data/dev0/report/emcu_report.dat        live（主盘，上传源）
/mnt/data3/emcu_data/dev0/report/emcu_report.dat        live（镜像，逐字节相同）
/mnt/data2|data3/emcu_flight/<tail>_<YYYYmmddHHMMSS>/    已封存航段（段名 = 落地时间）
/mnt/data2|data3/emcu_archive/untreated/<段名>.enc       待上传
/mnt/data2|data3/emcu_archive/done/<段名>.enc            已上传
```

- 记录头固定 6 字节：`4B unix 时间（大端）+ 2B 帧长（大端）`，后面是原始 UDP 帧（`append_one_record()` / `read_record_header()`）。
- 主盘是上传源，镜像盘只做冗余；镜像盘缺失只影响冗余，不影响包生成。
- `done/` 和旧段的清理由外部磁盘维护服务负责，daemon 只负责移动，不删除历史包。

### 4.3 封存（seal）

入口 `emcu_store_seal()`，由 store 线程执行，命令来自主线程 `request_seal()`。

```mermaid
flowchart TD
    A[live 树] --> B{有数据?}
    B -- 否 --> Z[返回 OK，段名为空]
    B -- 是 --> C[建段目录两盘<br/>emcu_flight/tail_时间]
    C --> D[freeze=1 持锁<br/>rename 搬 live 文件到段目录<br/>缺文件建空占位]
    D --> E[重建空 live 树<br/>freeze=0]
    E --> F[附件：bsp.log]
    F --> G[附件：device.data<br/>readFactoryData + readDeviceSoftInfo]
    G --> H[附件：alarm_history]
    H --> I[写 flight.info]
    I --> J[返回段名]
```

要点：

- 段名来自 `session.landing_ts`，所以重试时名字稳定；同名不做冲突后缀处理。
- `freeze` 只在“搬文件 + 重建空树”这一小段打开（`emcu_record_ts()` 见到 freeze 直接返回 OK，丢弃这一两秒的记录）；附件是 shell 命令，不能占着 freeze。
- 附件全部是尽力而为：`bsp.log`（`/var/log/rsyslog/platform/bsp.log`）、`device.data`、`alarm_history` 任何一项失败只告警，不影响封存结果。
- `flight.info` 字段：`tailNumber`、`devCnt`、`takeoffTime`、`landingTime`、`preTakeoffS`、`postLandingS`、`recovered`、每设备一行 `logQualityN`（0 未上电/跳过，1 完整，2 有失败）。
- 封存期间 `ctl.cmd_seal` 一直为 1，package 线程看到它就跳过扫描，所以段目录只会以“完整”状态被看到。

### 4.4 打包（package）

入口 `emcu_store_pkg_pending()` → `package_one_segment()`，由 package 线程执行。

1. `cmd_seal` 为 1 时整轮跳过。
2. 扫 `emcu_flight` 下的合法段名，一轮最多 8 个（`EMCU_SEG_PENDING_MAX`），剩下的下一轮。
3. 单个段：
   - `.enc` 已存在 → 只需删段目录；
   - 段目录无数据 → 判为空段，直接删（防止掉电在“建目录”和“搬数据”之间留下空包）；
   - 否则 `pack_begin(包名)` 登记为“正在写”，上传线程会跳过这个名字。
4. `tar -zcf /…/untreated/.emcu_stage.tar.gz -C <段目录> .`
5. `openssl aes-256-cbc -md md5 -salt -k Csw20#Qa` → `.emcu_stage.part`
6. `fsync` → `rename` 成 `<段名>.enc` → 再 `fsync` 目录。**先落盘再删段**，否则掉电可能同时丢包和丢记录。
7. 镜像盘 `cp` 一份（失败只告警）。
8. `pack_end()`，然后 `rm -rf` 两盘的段目录。
9. 任一步失败：段保留，退避 15/30/…/300 s 后重试；临时文件删掉。

`emcu_store_pkg_pending()` 返回 OK 才算“积压清空”，返回 ERROR（有失败或本轮满了）就继续保留 `cmd_package`。

### 4.5 上传（upload）

入口 `emcu_upload_task()`，**与状态机完全解耦**：没有命令、没有完成标志，也没有航段门控。

- 条件：`emcu_remote_ip` 非空，且 `wwan0_1` 处于 UP 且拿到地址（`emcu_wwan_valid()`）。5G 模块自己上电，服务不控制。
- 每秒扫一次 `untreated/`（data2 存在用 data2，否则用 data3），只处理以 `enc` 结尾的文件，并跳过 `emcu_store_pack_in_progress()` 为真的名字。
- 单个文件 `emcu_upload_one_file()`：`curl -T … sftp://…` 上传；`commu_port != 0` 时再发一条 MD5 校验消息（JSON 里带 `dataType:"emcu"`）等地面确认；`commu_port = 0` 表示地面没有校验服务，传完即成功。
- 成功：主盘、镜像盘同时 `rename` 到 `done/`（任一成功即可）。
- 失败：本轮中止，文件留在 `untreated/`，下一秒重试。没有单独的重试状态。

因此“什么时候停止采集”的准确回答是：**采集本身不停，航段的边界由“封存”实现**。封存把 live 文件整体搬走并立刻重建空文件，之后的记录属于下一个航段。

### 4.6 全链路

```mermaid
flowchart LR
    EMCU -->|"0x3900 报告 @report_port，1 Hz"| SERVE["serve 线程<br/>到达时间戳入环"]
    SERVE -->|"ring"| POLL["poll 线程<br/>每秒 drain + 快照发布"]
    CTRL["ctrl 线程"] -->|"0x1506 / 0x1504"| EMCU
    STTS["stts 线程"] -->|"0x1508 / 0x1502"| EMCU
    LAND["landing 线程"] -->|"0x1507 / 0x1505"| EMCU
    POLL --> STORE[(live 记录<br/>data2 + data3)]
    CTRL --> STORE
    STTS --> STORE
    LAND --> STORE
    STORE -->|"地面裁剪：每 60 s 保留 300 s"| STORE
    STORE -->|"封存：LANDED + 60 s"| SEG[(emcu_flight/段<br/>+ 附件 + flight.info)]
    SEG -->|"package：tar + openssl"| PKG[(untreated/*.enc)]
    PKG -->|"upload：curl sftp + 校验"| GND[地面服务器]
    PKG -->|"成功"| DONE[(done/*.enc)]
```

---

## 5. 参数与超时

| 参数 | 默认值 | 含义 |
| --- | --- | --- |
| `emcu_pre_takeoff_s` | 300 | 地面滚动保留窗口 |
| `emcu_post_landing_s` | 60 | 落地后到封存的等待 |
| `emcu.max_spu_addr` | 20 | 配置发现与状态轮询的地址上限（代码上限 60） |
| `EMCU_DISC_DEBOUNCE_NUM` | 10 | 去抖样本数 |
| `EMCU_WORKER_STALL_S` | 900 | 工作线程停滞告警阈值 |
| `EMCU_SEAL_STALL_S` | 900 | 封存命令回收阈值 |
| `EMCU_CMD_TIMEOUT_COPY_S` | 60 | 复制 / 删除命令预算 |
| `EMCU_CMD_TIMEOUT_DEVICE_S` | 120 | `readFactoryData` / `readDeviceSoftInfo` 预算 |
| `EMCU_CMD_TIMEOUT_ARCHIVE_S` | 600 | tar / openssl / 镜像复制预算 |
| `EMCU_SEG_PENDING_MAX` | 8 | 一次打包扫描的段数上限 |
| 封存/打包退避 | 15 → 300 s | 每次翻倍，封顶 300 s |

所有外部命令都走 `emcu_sys_run_command()`：`fork` + `/bin/sh -c`，按单调时钟计时，超时直接 `SIGKILL` 并打日志（含命令原文和预算）。不使用 `system()`，避免挂死的硬件命令永久阻塞工作线程。

---

## 6. 已知限制

1. 掉电恢复的段没有真实起飞时间：`takeoffTime=0`，`landingTime` 是恢复时刻，靠 `recovered=1` 区分。
2. 不做精确窗口过滤，起飞前窗口可能包含上一段地面/上次落地的少量记录。
3. 磁盘挂载状态只在启动时检查一次。启动时没挂上 data2，本次运行期间不会记录任何数据（日志会提示），需要重启服务。
4. 段名用落地时间，同名不做去重；正常情况不会出现同一秒两次落地。
5. `usbou/usbou_status.dat` 在当前版本不写入，USBOU 数据在 SPU 记录里。
6. 上传用 `curl -u` 传递口令，传输期间口令在进程列表中可见（与旧版 `lftp` URL 的暴露面相同）。
7. `done/` 与历史段目录不做清理，由外部服务负责。
