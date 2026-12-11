# EMCU 座椅电源采集服务 —— 架构与代码导读

> **适用对象**：第一次接触 `lib/emcu_daemon` 的开发者、联调/排障人员。
> **文档范围**：以 `emcu_collect.c`、`emcu_landing.c`、`emcu_state.c`、`emcu_store.c`、`emcu_sys.c`、`emcu_test.c`、`emcu_upload.c` 七个文件的逐行中文注释为基础，串起整个服务的运行模型。
> **代码基线**：`applications/lib/emcu_daemon`（RK3568，Linux 应用层）。
> **阅读建议**：先看第 0～4 章建立整体印象，再按第 5 章的数据通路深入，最后把第 10 章排障表当成工具书。
> **图形说明**：文中 8 张框图/时序图使用 Mermaid 语法；GitHub/GitLab 原生渲染，VS Code 需安装 Markdown Preview Mermaid Support 插件。

## 0. 30 秒速览

- **一个进程、十余个线程**：常驻 12 个（含 main），每次落地再临时创建一个 landing 线程；`main` 只做飞行阶段决策，其余线程执行采集、状态查询、封存、打包、上传、IPC。
- **两条采集主线**：`0x3900` 上报走 1 s 排空；EMCU/SPU 状态按 2 s/设备轮询（一轮 62 s）。
- **一次航次的生命周期**：起飞 → 采集 → 落地 → 拉日志 → 等 60 s → 封存 → 打包 `.enc` → 5G 上传。
- **数据双盘**：`/mnt/data2` 主盘、`/mnt/data3` 镜像；记录先写活动树，封存后变航段，打包后删航段。
- **六个关键数字**：3 s 离线、60 s 配置发现延迟、60 s 落地后窗口、300 s 地面保留窗口、2 s 状态槽位、900 s 卡死门限。
- **掉电不靠标记文件**：开机时"活动树非空就封存、航段非空就打包"，然后按全新航次运行。
- **读代码三原则**：不阻塞 1 s 线程、命令必须带代次、先落盘再删原始数据。

---

## 目录

0. [30 秒速览](#0-30-秒速览)
1. [服务定位与运行环境](#1-服务定位与运行环境)
2. [代码地图](#2-代码地图)
3. [线程模型](#3-线程模型)
4. [飞行生命周期与状态机](#4-飞行生命周期与状态机)
5. [数据通路详解](#5-数据通路详解)
6. [关键机制专题](#6-关键机制专题)
7. [核心数据结构](#7-核心数据结构)
8. [磁盘布局与记录格式](#8-磁盘布局与记录格式)
9. [协议速查](#9-协议速查)
10. [排障指南](#10-排障指南)
11. [建议阅读顺序与修改注意事项](#11-建议阅读顺序与修改注意事项)
12. [附录：常量速查与术语表](#12-附录常量速查与术语表)

---

## 1. 服务定位与运行环境

### 1.1 这个服务是做什么的

`emcu_daemon` 是**座椅电源（EMCU）数据采集服务**，运行在独立的 `emcu_run` 进程里（由 `usr-emcu.service` 管理），与 `data_daemon` 完全解耦。它负责：

1. 通过 UDP 与 EMCU 设备通信，周期性采集 EMCU / SPU / USBOU 状态；
2. 持续接收 EMCU 每秒主动上报的 `0x3900` 报文并落盘；
3. 落地时增量拉取 EMCU 与各 SPU 的系统日志；
4. 用 WOW/ENG1/NSG/ENG2 四路离散量判断起飞/落地，按航次切分数据；
5. 航次结束后把数据封存、打包加密（`.enc`），经 5G 用 SFTP 上传地面服务器；
6. 对 WEB 提供实时状态快照、sysapi 命令（设通道、查状态、升级、对时等）；
7. 提供地面功能测试（上报 + 上传自检）。

### 1.2 运行环境与外部依赖

| 项目 | 值 |
|---|---|
| 目标平台 | RK3568，Linux |
| 进程 | `emcu_run`（`emcu_daemon_main()` 进入） |
| 服务管理 | `usr-emcu.service` |
| EMCU 默认地址 | `172.16.0.5` |
| EMCU 命令/响应端口 | `9110`（EMCU 固定），本机响应口 `9111 + dev` |
| EMCU 上报端口 | 本机 `9120 + dev` |
| 5G 网卡 | `wwan0_1` |
| 地面服务器 | 标准 sshd SFTP，默认端口 `22` |
| 状态推送 | Unix socket `/tmp/emcu_status.sock` |
| WEB sysapi | Unix socket `/tmp/emcu_sysapi.sock` |
| 离散量推送 | Unix datagram socket `/tmp/emcu_disc.sock` |

### 1.3 配置来源

启动时由 `emcu_daemon.c` 的 `load_daemon_config()` 从 `local.conf` 读取，键名为 `emcu_*`，缺失时使用默认值：

| 配置项 | 默认值 | 说明 |
|---|---|---|
| `emcu_ip` | `172.16.0.5` | 支持逗号分隔多台 EMCU |
| `emcu_port` | `9110` | EMCU 命令端口 |
| `emcu_resp_port` | `9111` | 本机响应接收口（第 N 台 +N） |
| `emcu_report_port` | `9120` | 本机上报接收口（第 N 台 +N） |
| `emcu_max_spu_addr` | `20` | 配置发现/状态遍历的 SPU 地址上限 |
| `emcu_pre_takeoff_s` | `300` | 地面滚动保留窗口 |
| `emcu_post_landing_s` | `60` | 落地后继续采集窗口 |
| `emcu_remote_ip/port` | 空 / `22` | 地面服务器 |
| `emcu_remote_user/password` | `admin/admin` | SFTP 登录 |
| `emcu_remote_dir` | 空 | 登录目录下的子目录 |
| 飞机尾号 | `EMCU` | 用于航段名与包名 |

> 注意：`EMCU_MAX_EMCU` 目前为 1，但客户端、落盘目录 `dev<N>/`、端口偏移都按多台设计，扩容时主要改这个宏与配置。

---

## 2. 代码地图

### 2.1 文件职责

| 文件 | 角色 | 运行线程 | 是否本文档重点 |
|---|---|---|---|
| `emcu_daemon.c` | 进程入口：加载配置、建客户端、起线程 | main | 上下文 |
| `emcu_client.c` / `emcu_frame.c` / `emcu_codec.c` | UDP 事务、上报环形队列、组帧/解析 | emcu-serve | 上下文 |
| `emcu_sched.c` | 对时、配置发现、状态遍历（会阻塞） | emcu-ctrl / emcu-stts | 上下文 |
| `emcu_status.c` / `emcu_status_json.c` | WEB 状态表、快照 JSON、落盘与推送 | 调用方线程 | 上下文 |
| `emcu_push.c` / `emcu_ipc.c` / `emcu_ipc_upgrade.c` | 状态推送、WEB sysapi、升级 | emcu-push / emcu-ipc | 上下文 |
| `emcu_disc.c` / `emcu_notify.c` | 离散量接收 | emcu-disc | 上下文 |
| `emcu_diag.c` | 诊断日志、配置/状态解析校验、序列号编码 | 调用方线程 | 上下文 |
| **`emcu_collect.c`** | 严格 1 s 上报排空 + 墙钟跳变 + 快照发布 | emcu-poll | ✅ 已逐行注释 |
| **`emcu_landing.c`** | 每次落地的日志收集（0x1507 / 0x1505） | landing 线程 | ✅ |
| **`emcu_state.c`** | 飞行阶段状态机、命令下发、看门狗 | main | ✅ |
| **`emcu_store.c`** | 双盘记录、封存、地面裁剪、打包 | emcu-store / emcu-package | ✅ |
| **`emcu_sys.c`** | 带超时的 shell 命令执行器 | 调用方线程 | ✅ |
| **`emcu_test.c`** | 地面功能测试 | emcu-test | ✅ |
| **`emcu_upload.c`** | 5G SFTP 上传 | emcu-upload | ✅ |

### 2.2 目录结构

```text
applications/
├── include/
│   ├── external/            # 平台 API（runShell、getDeviceConfig 等）
│   └── internal/
│       ├── emcu_daemon.h    # 守护进程公共类型/宏/API（本服务的"总纲"）
│       └── emcu_icd.h       # EMCU 协议：消息码、帧格式、结构体、地址规则
├── lib/
│   ├── emcu_daemon/         # 本服务（本文档对象）
│   ├── emcu_icd/            # 协议客户端、帧编解码
│   ├── emcu_notify/         # 离散量推送端（被 data_daemon 使用）
│   └── ...
└── tools/
    ├── emcu_run/            # 进程 main
    └── sys-api/             # 地面/调试用命令行工具
```

---

## 3. 线程模型

### 3.1 线程清单

`emcu_daemon_main()` 初始化完成后创建 11 个 detached 线程，加上主线程共 12 个：

| 线程名 | 入口函数 | 节拍 | 允许阻塞？ | 主要职责 |
|---|---|---|---|---|
| `main` | `emcu_state_monitor()` | 1 s | ❌ 禁止 | 飞行阶段、离散量去抖、下发所有命令 |
| `emcu-serve` | `emcu_client_serve()` | 事件驱动 | ✅ | UDP 收包、响应分发、0x3900 入环形队列 |
| `emcu-poll` | `emcu_collect_poll_task()` | 严格 1 s | ❌ 禁止 | 排空上报、落盘、墙钟跳变、发布快照 |
| `emcu-ctrl` | `emcu_collect_control_task()` | 1 s/次操作 | ✅ | 0x1506 对时、0x1504 配置发现 |
| `emcu-stts` | `emcu_collect_status_task()` | 2 s/设备 | ✅ | 0x1508 + 0x1502 状态遍历 |
| `emcu-store` | `emcu_store_task()` | 1 s 查命令 | ✅ | 封存（搬记录树）、地面裁剪 |
| `emcu-package` | `emcu_package_task()` | 1 s 查命令 | ✅ | tar + openssl + 镜像拷贝 + 删航段 |
| `landing`（临时） | `landing_sequence_thread()` | 每次落地一个 | ✅ | 拉取 EMCU/SPU 日志 |
| `emcu-upload` | `emcu_upload_task()` | 1 s | ✅ | 清空 `untreated/`，SFTP 上传 |
| `emcu-ipc` | `emcu_ipc_task()` | 事件驱动 | ✅ | WEB sysapi |
| `emcu-disc` | `emcu_disc_task()` | 事件驱动 | ✅ | 接收离散量推送 |
| `emcu-push` | `emcu_push_task()` | 事件驱动 | ✅ | WEB 状态实时推送 |
| `emcu-test` | `emcu_test_task()` | 1 s 查触发 | ✅ | 地面功能测试 |

> 所有线程栈固定 256 KB（`EMCU_THREAD_STACK_SIZE`），不是默认的 8 MB。

### 3.2 线程协作总览

```mermaid
flowchart TB
    subgraph EXT["外部实体"]
        EMCU["EMCU 设备<br/>UDP 9110/9111/9120"]
        STARTPROC["start 进程<br/>独占 WOW/ENG1/NSG/ENG2 GPIO"]
        WEB["WEB / 地面工具"]
        GROUND["地面服务器<br/>SFTP"]
    end

    subgraph PROC["emcu_run 进程"]
        SERVE["emcu-serve<br/>UDP 收包 / 上报环形队列"]
        POLL["emcu-poll<br/>严格 1 s，不阻塞"]
        CTRL["emcu-ctrl<br/>对时 + 配置发现"]
        STTS["emcu-stts<br/>状态遍历 2 s/设备"]
        MAIN["main 状态机<br/>阶段 + 命令源"]
        LAND["landing 线程<br/>0x1507 / 0x1505"]
        STORE["emcu-store<br/>封存 + 裁剪"]
        PACK["emcu-package<br/>tar + openssl"]
        UPLOAD["emcu-upload<br/>SFTP"]
        DISC["emcu-disc<br/>离散量接收"]
        IPC["emcu-ipc<br/>sysapi 服务"]
        PUSH["emcu-push<br/>状态推送"]
        TEST["emcu-test<br/>功能测试"]
        STAT[("状态表 / 快照")]
    end

    EMCU <--> SERVE
    SERVE -->|"0x3900 环形队列"| POLL
    POLL -->|"原始帧落盘"| STORE
    POLL -->|"更新状态表"| STAT
    POLL -->|"发布快照"| STAT
    STAT --> PUSH
    STAT --> IPC
    CTRL <--> SERVE
    STTS <--> SERVE
    LAND <--> SERVE
    MAIN -->|"cmd_land"| LAND
    MAIN -->|"cmd_seal / cmd_trim"| STORE
    MAIN -->|"cmd_package"| PACK
    STORE -->|"航段目录"| PACK
    PACK -->|".enc 包"| UPLOAD
    UPLOAD --> GROUND
    STARTPROC -->|"DISC 报文"| DISC
    DISC -->|"g_emcu.disc_vals"| MAIN
    MAIN -->|"阶段/状态"| TEST
    WEB <--> IPC
    WEB <--> PUSH
```

**读图要点**：

- **主线程只做决策**，任何耗时动作都变成"命令 + 完成标志"交给工作线程；
- **上报与状态是两条独立通道**：上报走 `emcu-poll`（1 s，不允许阻塞），状态查询走 `emcu-stts`（2 s/设备，允许超时）；
- **数据流是单向的**：设备 → 队列 → 记录/状态表 → 快照/包 → 地面，不存在反向依赖。

### 3.3 为什么要把"1 s 排空"独立出来

一次 UDP 事务内部有 `T1 = 1 s`、最多 2 次重传，最坏约 3 s。如果让采集线程自己发请求：

- 一个地址不存在就会把 1 s tick 拉长到 4 s，上报排空节奏被打乱；
- 更糟的是会误判"EMCU 离线/重连"，触发多余的对时与配置发现。

因此代码把**会阻塞的事务全部赶到 `emcu_sched.c`**，采集线程只碰内存和文件，保证 tick 恒定。这是理解整个服务的第一原则。

---

## 4. 飞行生命周期与状态机

### 4.1 状态定义

| 状态 | 含义 | 进入条件 |
|---|---|---|
| `INIT` | 上电初始，等待第一组可信离散量 | 进程启动 |
| `GROUND` | 地面，滚动裁剪生效 | 四路离散量全有效 / 落地链路结束 |
| `INFLIGHT` | 空中，数据属于当前航次 | 任一路离散量无效（起飞） |
| `LANDED` | 已落地，收日志 + 等后置窗口 + 封存 | 四路离散量全有效 |

### 4.2 状态迁移

```mermaid
stateDiagram-v2
    [*] --> INIT
    INIT --> GROUND: 四路离散量全有效
    INIT --> INFLIGHT: 任一路离散量无效
    GROUND --> INFLIGHT: 起飞，记录 takeoff_ts，session.id++
    INFLIGHT --> LANDED: 四路离散量全有效，记录 landing_ts
    LANDED --> GROUND: 落地序列完成 且 封存完成 且 无待起飞
    LANDED --> INFLIGHT: 同上，但期间看到过起飞
    note right of LANDED
        landing_ts 固定后，
        等 post_landing_s 窗口结束才下发封存
    end note
```

几个容易踩的细节（`emcu_state.c` 注释里有展开）：

1. **去抖是 11 次而非 10 次**：计数从 0 开始，`> EMCU_DISC_DEBOUNCE_NUM` 才确认，所以实际要求 11 个连续相同采样，约 11 s。
2. **落地后窗口**：落地后继续采集 `post_landing_s`（默认 60 s），窗口结束才封存，保证落地瞬间的数据完整。
3. **落地/封存期间又起飞**：不立刻切 `INFLIGHT`，而是置 `s_takeoff_pending`，等"落地序列 + 封存"走完再开新航次。期间数据仍归旧航次，这个重叠是设计接受的。
4. **起飞取消**：`LANDED` 状态下又变回四路有效，直接清 `s_takeoff_pending`，不产生新航次。
5. **生成号（generation）**：`land_gen` 每次落地自增。落地线程结束时比对，不一致就丢弃结果，防止旧线程把新落地标记成完成。

### 4.3 命令/完成块

主线程与工作线程之间只通过 `g_emcu.ctl` 通信（`emcu_ctl_t`）：

| 命令 | 完成标志 | 执行者 | 说明 |
|---|---|---|---|
| `cmd_land` | `land_done` | landing 线程 | 落地日志序列 |
| `cmd_seal` | `seal_done` / `seal_ok` / `seal_name` | emcu-store | 封存活动记录树 |
| `cmd_package` | `package_done` | emcu-package | 打包积压航段 |
| `cmd_trim` | 无（清命令即完成） | emcu-store | 地面滚动裁剪 |
| `freeze` | — | emcu-store 置位/清零 | 封存临界区（搬文件期间丢弃新记录） |

每个命令都配一个 `*_gen` 代次。工作线程回填结果前比对代次：**只有发起该命令的代次才能报告完成**，迟到的旧结果会被丢弃。

---

## 5. 数据通路详解

### 5.1 上报采集（0x3900）

```mermaid
flowchart LR
    A["EMCU 每秒 1 帧<br/>0x3900 上报"] --> B["emcu-serve 收包<br/>打到达时间戳"]
    B --> C[("16 帧环形队列<br/>满了覆盖最旧")]
    C --> D["emcu-poll 每 1 s 排空"]
    D --> E["emcu_store_record_ts<br/>写 data2 与 data3"]
    D --> F["emcu_status_report_update<br/>状态 + 故障码"]
    F --> G["emcu_status_publish"]
    G --> H["快照 /tmp/emcu_status.sock"]
    G --> I["emcu_status.json<br/>变化立即写，否则 30 s"]
```

**关键点**：

- **到达时间戳**：落盘用的是收包时刻，不是排空时刻。排空被延迟时记录时间仍然准确。
- **离线/重连判定**：本次到达时间与上次相差 > `EMCU_STATUS_OFFLINE_REPORT_S`（3 s，含首帧）即视为重连：
  - `report_seen = 1`；
  - `sync_done = 0`（控制线程会补一次 0x1506 对时）；
  - `discover_due_s = 到达时间 + 60 s`（重新配置发现）。
- **快照落盘策略**：任何单元状态变化立即写，否则最多每 30 s 写一次，避免磨损 flash。
- **发布节奏**：每个 poll tick（1 s）都会重建快照并唤醒推送客户端，但磁盘写受上面策略限制。

### 5.2 对时与配置发现（emcu-ctrl）

```mermaid
sequenceDiagram
    autonumber
    participant S as emcu-serve
    participant P as emcu-poll
    participant C as emcu-ctrl
    participant E as EMCU
    S->>P: 0x3900 进入环形队列
    P->>P: 首帧或离线重连，sync_done=0，discover_due=+60s
    P->>P: 墙钟跳变 >2 s，全部设备 sync_done=0
    loop 每 1 s
        C->>E: 0x1506 对时（sync_done=0 时）
        E-->>C: 0x9506 应答
        C->>C: sync_done=1
    end
    Note over C: 首帧后 60 s 才开始配置发现
    loop 每个 tick 查一个地址
        C->>E: 0x1504 id=0x0000（EMCU 自身）
        E-->>C: 0x9504 CI 单元
        C->>E: 0x1504 id=x 左移 8 位（SPU 1..max）
        E-->>C: 0x9504 SPU + 其所有 USBOU CI 单元
    end
    C->>C: 更新 spu_addrs / usbou_addrs / 状态表 / 日志台账
```

**要点**：

- 对时的触发源有三个：**首帧/重连、起飞、墙钟跳变**。
- 配置发现延迟 60 s，是为了等设备上电稳定；发现过程一次只查一个地址，不阻塞采集。
- 一个 SPU 的 `0x1504` 应答同时带回它下面所有 USBOU 的配置，所以不需要逐台查 USBOU。
- 发现成功时会调用 `emcu_log_idx_refresh()`：同一地址序列号变了（换件）就把日志索引归零。
- `discover_idx` 游标：`0` = 待查 EMCU，`1..max` = SPU 走查，`max+1` = 完成。

### 5.3 状态遍历（emcu-stts）

- 顺序：先 EMCU 状态 `0x1508`，再对 SPU 地址 `1..max_spu_addr` 逐个发 `0x1502`。
- 节拍：**每台设备 2 s（从槽位开始计时）**，一整轮结束后暂停 **20 s**。
- 21 台设备全在时一轮 = `2 + 2×20 + 20 = 62 s`。
- 地址不存在时查询会超时约 3 s，超出 2 s 预算；超时部分从 20 s 轮间暂停里扣，保证整轮周期稳定（总超时不超过 20 s 时）。
- `0x1502` 应答里已包含该 SPU 下所有 USBOU 状态，因此**不单独轮询 USBOU**；`0x1503` 只留给 WEB 按需查询。
- 每次查询的原始帧都会落盘，并更新 WEB 状态表。
- 离线判定：
  - SPU：连续 3 个轮询周期超时；
  - USBOU：不在所属 SPU 最近一次成功 `0x1502` 的集合里（立即），或所属 SPU 离线；
  - EMCU：3 s 没有 `0x3900` 上报。

### 5.4 落地日志收集（0x1507 / 0x1505）

一次落地会创建一个 detached 线程，只收集 EMCU 与 SPU 的日志（USBOU 没有日志）。流程：

```mermaid
flowchart TB
    A["落地：enter_landed<br/>cmd_land=1，land_gen++"] --> B["landing 线程启动<br/>sleep 1 s 等最后上报"]
    B --> C["对每台设备：EMCU 0x0000，再 SPU x 左移 8 位"]
    C --> D["0x1507 查日志状态<br/>CURRENT=N，容量=PREV"]
    D --> E{"读台账<br/>上次序号 old"}
    E -->|"无记录"| F["全量窗口<br/>first=max(N-P+1,1)"]
    E -->|"序号相同"| G["跳过：无新日志"]
    E -->|"old 大于 N"| F
    E -->|"差值在 1 到 P"| H["增量<br/>first=old+1，需 N-old 条"]
    E -->|"差值超过 P"| F
    F --> I["0x1505 分段拉取<br/>每次最多 30 条"]
    H --> I
    I --> J{"全部到手？"}
    J -->|"是"| K["推进台账序号 = N"]
    J -->|"否"| L["保留旧序号<br/>下次落地重试同区间"]
    K --> M["下一台设备"]
    L --> M
```

**要点**：

- 台账文件：`/mnt/software/emcu_log_idx.cfg`，一行一个 `地址 序列号 序号`，用"临时文件 + rename"原子替换。
- 单次请求最多 30 条；实际条数由响应长度推算（`(载荷-9)/16`），不信任 `LOG_LEN` 字段语义。
- 从"现存最老的一条"（`N-P+1`）开始拉，而不是已被覆盖的 `N-P`，避免重复条目。
- 连续失败 3 次才放弃本次拉取；完整拉取后才推进序号。
- 日志质量写进 `flight.info`：`0` 跳过（未上电）、`1` 完整、`2` 有失败。
- 线程创建失败时直接把 `land_done=1`、质量记 2，**绝不阻塞打包**。

### 5.5 封存 → 打包 → 上传

这是"一个航次如何变成地面上的一个包"的完整链路：

```mermaid
sequenceDiagram
    autonumber
    participant M as 状态机
    participant L as landing
    participant S as emcu-store
    participant P as emcu-package
    participant U as emcu-upload
    participant G as 地面服务器

    M->>L: 落地，cmd_land=1
    L->>L: 0x1507 / 0x1505 拉日志
    L-->>M: land_done=1，log_quality
    M->>M: 等 post_landing_s（默认 60 s）
    M->>S: cmd_seal=1，seal_gen++
    S->>S: freeze=1
    S->>S: 活动树 devN/ 改名为<br/>emcu_flight/尾号_落地时间/
    S->>S: 重建空活动树，freeze=0
    S->>S: 附加 bsp.log / device.data /<br/>alarm_history / flight.info
    S-->>M: seal_done=1，seal_ok=1，seal_name
    M->>M: 置 s_landing_sealed=1
    M->>P: cmd_package=1，package_gen++
    P->>P: 扫描 emcu_flight（每批最多 8 个）
    P->>P: tar 写 .emcu_stage.tar.gz
    P->>P: openssl aes-256-cbc 加密
    P->>P: fsync + rename 成 .enc
    P->>P: 拷贝到 data3
    P->>P: 删除原始航段
    P-->>M: package_done=1
    U->>U: 每 1 s 扫描 untreated/*.enc<br/>跳过打包中的包
    U->>G: curl SFTP 上传
    U->>U: 移到 done/（两块盘）
```

**为什么是这个顺序**：

1. **先落盘、再删原始记录**：包 fsync + rename 成功、镜像也拷完，才 `rm -rf` 航段。否则掉电可能"包没了、记录也删了"，直接丢一个航次。
2. **封存时 freeze**：搬文件期间新记录会被丢弃（只持续毫秒级），避免写到正在搬迁的旧文件。
3. **封存与打包互斥**：`cmd_seal` 置位期间打包线程不扫描航段目录，避免把写了一半的航段打进去。
4. **打包失败只退避**（15→30→…→300 s），航段保留，下次重试包名不变（不会产生重复包）。
5. **上传只认最终包**：`pack_begin/pack_end` 链表让上传任务跳过正在构建的 `.enc`；`untreated/` 里的半成品永远不会被发送。

### 5.6 地面滚动裁剪

- 触发：`GROUND` 状态下每 60 个 tick（约 60 s）下发一次 `cmd_trim`。
- 范围：`0x3900 上报 / SPU / USBOU / EMCU 状态` 四类高频记录；日志、配置不裁。
- 规则：只保留最近 `pre_takeoff_s`（默认 300 s）窗口，`filter_record_file()` 流式读 → 写临时文件 → `rename` 替换。
- 安全：任何写/刷盘/rename 失败都保留源文件；记录头按原大端格式写回，否则下一轮会解析错乱。
- 与追加互斥：`s_store_mutex` 同时保护"追加"和"过滤重写"。

### 5.7 异常掉电恢复

没有标记文件，开机时用两个事实判断：

```mermaid
flowchart TB
    A["上电：emcu_daemon_main"] --> B["emcu_store_init<br/>探测 data2/data3、建目录、清打包临时文件"]
    B --> C["emcu_status_init"]
    C --> D["emcu_state_init<br/>INIT + 预置 cmd_package=1"]
    D --> E{"活动记录树非空？"}
    E -->|"是"| F["同步封存<br/>recovered=1<br/>takeoff_ts=0<br/>landing_ts=恢复时刻"]
    E -->|"否"| G["干净启动"]
    F --> H["起所有线程"]
    G --> H
    H --> I["打包线程处理 emcu_flight 遗留航段"]
    I --> J["按全新航次运行<br/>不重建任何阶段"]
```

- 掉电时正在飞：活动树有数据 → 封成一个"恢复航段"，`recovered=1`，起飞时间未知记 0。
- 掉电时正在封存/打包：航段目录已存在 → 由启动打包命令处理；空航段直接丢弃，不会打成空包。
- 恢复动作在**任何工作线程启动前**同步执行，此时没有 1 s tick 需要保护，也没有新记录会混入。

### 5.8 地面功能测试

```mermaid
flowchart LR
    A["start-functions-test.sh<br/>touch /run/test_start_EMCU"] --> B["emcu-test 发现使能文件"]
    B --> C{"pgrep 到测试脚本？"}
    C -->|"否"| D["删使能文件，跳过"]
    C -->|"是"| E{"状态 = GROUND？"}
    E -->|"否"| F["结果文件写 FAIL"]
    E -->|"是"| G{"四路离散量有效<br/>且 5G 可用？"}
    G -->|"否"| F
    G -->|"是"| H["上报测试：20 s 窗口<br/>每台设备必须有新 0x3900"]
    H --> I["上传测试：/run/TEST_尾号_时间戳.enc<br/>4 KB 临时包"]
    I --> J["emcu_upload_one_file<br/>与生产同一事务"]
    J --> K["/run/test_result_EMCU"]
```

- 结果文件每次覆盖写，所有分支都会生成完整报告。
- 上报判定以状态表的"最近上报时间"为准，文件大小只作参考（裁剪可能重写文件）。
- 上传失败可用于区分"5G 链路问题"与"传输/服务器问题"。

### 5.9 WEB 接口与状态推送

- **sysapi**（`/tmp/emcu_sysapi.sock`）支持命令：
  `setPower`、`setSpu`、`getSpuStatus`、`getUsbouStatus`、`getConfigInfo`、`getLog`、`syncTime`、`getLogStatus`、`getEmcuStatus`、`getStatusList`、`upgrade`、`upgradeData`。
- **状态推送**（`/tmp/emcu_status.sock`）：每次 `emcu_status_publish()` 产生一条以换行结尾的 JSON，流式 socket 广播给所有客户端。
- **快照文件**：`/mnt/data2/emcu_status.json` 与 `/mnt/data3/emcu_status.json`，挂载缺失时非致命。

---

## 6. 关键机制专题

### 6.1 严格 1 s tick 与阻塞隔离

| 线程 | 是否允许阻塞 | 原因 |
|---|---|---|
| emcu-poll | 否 | 决定上报排空与离线判定的准确性 |
| main | 否 | 决定阶段迁移与看门狗的时效 |
| emcu-ctrl / emcu-stts | 是 | 单次事务最坏 3 s，独立线程承受 |
| emcu-store / emcu-package | 是 | shell 命令预算最高 600 s |
| emcu-upload | 是 | curl 最长 300 s |
| landing | 是 | 每台设备多次事务 + 1 s 间隔 |

**扩展代码时的铁律**：不要在 `emcu_collect_poll_task()` / `emcu_state_monitor()` 里调用任何可能阻塞的函数（事务、shell、文件大拷贝、`system`）。需要做就发命令给工作线程。

### 6.2 generation（代次）防串扰

| 代次 | 自增时机 | 作用 |
|---|---|---|
| `land_gen` | 每次进入 LANDED | 旧落地线程的结果作废 |
| `seal_gen` | 每次 `request_seal()` | 旧封存结果作废；看门狗回收时也自增 |
| `package_gen` | 每次封存成功触发打包 | 旧打包轮次不能报告完成 |

工作线程的固定写法：**取代次 → 执行 → 代次未变才回填完成标志**。新增命令时请沿用这个模式，否则会出现"新命令被旧结果标记完成"。

### 6.3 freeze 临界区

`g_emcu.ctl.freeze` 只包住封存的"搬文件 + 重建活动树"：

- 置位期间 `emcu_store_record_ts()` 直接返回 OK 并丢弃记录；
- 持续时间是纯文件 rename + mkdir，毫秒级；
- 附件复制（shell 命令）在 freeze 之外，不停止记录。

### 6.4 双盘冗余："双写单读"

- **写**：每条记录同时追加到 `/mnt/data2/emcu_data` 与 `/mnt/data3/emcu_data`（可用时）。
- **读/上传**：只从 data2 的 `untreated/` 上传；data2 不可用时退回 data3。
- **挂载缺失**：启动时探测一次，某块盘不可用只是"少一份"，不影响流程。
- **镜像一致性**：封存、航段、包、`done/` 搬迁都做两份；镜像拷贝失败只告警，不阻塞主流程。

### 6.5 心跳与看门狗

| 看门狗 | 门限 | 判定 |
|---|---|---|
| 工作线程卡死 | `EMCU_WORKER_STALL_S` = 900 s | 有命令在途且心跳超过 900 s 未更新，打一条 ERR（每个事件一条） |
| 封存卡死 | `EMCU_SEAL_STALL_S` = 900 s | 回收命令、代次自增、按退避重试 |
| INIT 静默 | `EMCU_INIT_WARN_S` = 300 s | 完全没有离散量推送时周期告警 |

心跳值用**单调时钟**秒，网络对时改墙钟不会伪造"卡死"。

### 6.6 超时预算一览

| 场景 | 预算 | 说明 |
|---|---|---|
| 单次 UDP 事务 | 1 s × 3 次尝试 | ICD：T1=1000 ms，最多 2 次重传 |
| 配置发现单个地址 | 同上 | 一次一个地址，1 s 一个 tick |
| 状态槽位 | 2 s | 超时部分从轮间 20 s 暂停里扣 |
| 文件复制 / 删除 | 60 s | `EMCU_CMD_TIMEOUT_COPY_S` |
| 工厂数据 / 设备信息 | 120 s | `EMCU_CMD_TIMEOUT_DEVICE_S` |
| tar / openssl / 镜像拷贝 | 600 s | `EMCU_CMD_TIMEOUT_ARCHIVE_S` |
| curl 连接 / 整体 | 20 s / 300 s | 命令自带参数 |
| shell 轮询时间片 | 20 ms | 超时检测精度 |

`emcu_sys_run_command()` 超时后 `SIGKILL` 子进程并回收，绝不留僵尸。

### 6.7 离散量去抖

- 四路：WOW（0）、ENG1（1）、NSG（2）、ENG2（3）。
- 数据由 data_daemon 每秒推送 `DISC <wow> <eng1> <nsg> <eng2>` 到 `/tmp/emcu_disc.sock`（GPIO 由 start 进程独占）。
- 去抖：连续 11 次相同采样才改变状态；没有推送时保持上次状态。
- 地面 = 四路全有效（1）；否则按空中处理。

### 6.8 墙钟跳变检测

`check_wall_clock_jump()` 每个 tick 比较：

```
漂移 = 墙钟增量 − 单调时钟增量
|漂移| > EMCU_TIME_JUMP_S（2 s）→ 墙钟被拨动 → 所有设备 sync_done=0
```

前提是 poll 线程本身不阻塞，所以两个增量的差只可能来自时间被修改。

### 6.9 日志增量与换件识别

- 台账三元组：`地址`、`8 字节序列号（16 个十六进制字符）`、`上次已拉序号`。
- 编号规则：序号从 1 开始，环形容量 `PREV_LOG_ENTRY`，现存最老 = `CURRENT - PREV + 1`。
- 三种特殊分支：
  - `old == CURRENT`：无新日志，跳过；
  - `old > CURRENT`：设备复位/换件，按全量窗口；
  - `CURRENT - old > PREV`：中间已被覆盖，按全量窗口。
- 只有完整拉取成功才推进序号；失败下次重拉同一区间。
- 配置发现时序列号变化 → 序号归零（换件）。

### 6.10 安全边界

| 风险 | 防护 |
|---|---|
| 配置尾号拼进 shell 命令 | `sanitize_segment_name()` 只保留字母数字 `-` `_` |
| 目录名拼进 `rm -rf` | `is_segment_name_valid()` 校验后才执行 |
| 密码含单引号破坏 `-u 'u:p'` | 检测到直接拒绝上传 |
| `system()` 卡死 | 生产路径统一走 `emcu_sys_run_command()` 超时执行器 |
| 半成品包被上传 | `pack_begin/pack_end` 链表 + 只有最终 rename 后才可见 |
| 记录丢失（裁剪/封存） | 失败保留源文件、先 fsync 包再删航段 |

> 注意：上传使用的 `runShell()` 底层是 `system()`，本身没有超时，依赖 curl 的 `--connect-timeout/--max-time` 兜底（`emcu_upload.c` 注释中已标注）。

---

## 7. 核心数据结构

### 7.1 全局上下文 `g_emcu`（`emcu_ctx_t`）

| 字段 | 说明 |
|---|---|
| `cfg` | 全部配置（IP、端口、窗口、SFTP、尾号） |
| `dev_cnt` / `dev[]` | 已配置的 EMCU 设备数/上下文 |
| `state` | 飞行阶段，仅主线程写 |
| `session` | 当前/上一航次元信息（id、起飞/落地/封存时间、recovered） |
| `landing_mono_ts` | 落地单调时刻，用于后置窗口 |
| `land_gen` | 落地代次 |
| `ctl` | 命令/完成块，见 4.3 |
| `worker_beat_s[]` | 工作线程心跳（单调秒） |
| `disc_mutex` / `disc_vals[]` / `disc_recv` | 离散量推送值 |

### 7.2 设备上下文 `emcu_dev_t`（每台 EMCU 一份）

| 字段 | 说明 |
|---|---|
| `client` | UDP 客户端（响应口 + 上报口） |
| `report_seen` | 是否收到过 0x3900 |
| `sync_done` | 对时是否完成（0 = 需要 0x1506） |
| `discover_idx` / `discover_due_s` | 配置发现游标与到期时刻 |
| `spu_addrs[]` / `spu_cnt` | 已发现的 SPU 编号 |
| `usbou_addrs[]` / `usbou_cnt` | 已发现的 USBOU 地址（`x<<8｜y`） |
| `log_quality` | 落地日志质量（0/1/2） |

### 7.3 状态表（`emcu_status_dev_t`）

- `emcu`：EMCU 汇总状态（NORMAL/FAULT/OFFLINE、故障码、最近上报时间、0x1508 值、BIT_REPORT）。
- `spu[]`：按 SPU 编号索引（槽 0 不用），含状态字、连续超时计数、总功率、温度。
- `usbou[]`：地址、所属 SPU、状态字节、功率/温度。
- `cfg[]`：配置条目（地址、硬件版本、序列号、软件版本）。

---

## 8. 磁盘布局与记录格式

### 8.1 目录树

```text
/mnt/data2/                       # 主盘（上传源）
├── emcu_data/                    # 当前航次活动记录（未封存）
│   └── dev0/
│       ├── report/emcu_report.dat        # 0x3900 上报
│       ├── report/emcu_status.dat        # 0x1508 EMCU 状态
│       ├── spu/spu_status.dat            # 0x1502 SPU 状态
│       ├── usbou/usbou_status.dat        # 0x1503 USBOU 状态
│       ├── config/config_info.dat        # 0x1504 配置
│       ├── logstatus/log_status.dat      # 0x1507 日志状态
│       └── logstatus/log_data.dat        # 0x1505 日志数据
├── emcu_flight/                  # 已封存、待打包航段
│   └── EMCU_20260101120000/
│       ├── dev0/...（同上布局）
│       ├── bsp.log               # 平台 BSP 日志快照
│       ├── device.data           # 工厂数据 + 设备软件信息
│       ├── alarm_history         # 平台告警历史
│       └── flight.info           # 航次元信息
├── emcu_archive/
│   ├── untreated/                # 待上传 .enc
│   └── done/                     # 已上传
├── emcu_status.json              # WEB 状态快照
└── ...

/mnt/data3/                       # 镜像盘（同布局，内容一致）
/mnt/software/emcu_log_idx.cfg    # 日志拉取台账
```

### 8.2 记录格式

每条记录：

```text
+----------------+----------------+-------------------------+
| 4 字节 unix 时间 | 2 字节帧长      | N 字节原始 UDP 帧         |
| 大端            | 大端            | 按 ICD 解析              |
+----------------+----------------+-------------------------+
```

- 追加与过滤都使用同一大端格式，`read_record_header()` 负责解码。
- 帧长上限 `EMCU_RECV_BUF_MAX`（1600），超出即视为文件损坏。
- 原始帧不做二次封装，地面侧可直接按 ICD 解析。

### 8.3 打包产物

- 命名：`<航段名>.enc`，例如 `EMCU_20260101120000.enc`。
- 内容：航段目录的 `tar -zcf` 归档，再用 `openssl aes-256-cbc -md md5 -salt` 加密。
- 上传：curl SFTP `-T` 到 `sftp://<地面IP>:<端口>/<远端目录>/`。
- 同一航段重试不会产生重复包（包名由航段名派生）。

---

## 9. 协议速查

### 9.1 消息码

| 消息码 | 应答 | 方向 | 用途 | 触发者 | 落盘文件 |
|---|---|---|---|---|---|
| `0x3900` | 无 | EMCU → 本机 | 周期上报 | EMCU 每 1 s | `report/emcu_report.dat` |
| `0x1300` | `0x4200` | 本机 → EMCU | 设置功率通道 | WEB / 调试 | — |
| `0x1501` | `0x9501` | 本机 → EMCU | 设置 SPU 通道 | WEB / 调试 | — |
| `0x1502` | `0x9502` | 本机 → EMCU | 查 SPU 状态（含 USBOU） | emcu-stts / WEB | `spu/spu_status.dat` |
| `0x1503` | `0x9503` | 本机 → EMCU | 查 USBOU 状态 | 仅 WEB | `usbou/usbou_status.dat` |
| `0x1504` | `0x9504` | 本机 → EMCU | 查配置（SPU + USBOU） | emcu-ctrl / WEB | `config/config_info.dat` |
| `0x1505` | `0x9505` | 本机 → EMCU | 拉日志数据（≤30 条/次） | landing / WEB | `logstatus/log_data.dat` |
| `0x1506` | `0x9506` | 本机 → EMCU | 对时 | emcu-ctrl / WEB | — |
| `0x1507` | `0x9507` | 本机 → EMCU | 查日志状态（当前序号/容量） | landing / WEB | `logstatus/log_status.dat` |
| `0x1508` | `0x9508` | 本机 → EMCU | 查 EMCU 状态 | emcu-stts / WEB | `report/emcu_status.dat` |
| `0x150A` | `0x950A` | 本机 → EMCU | 升级 | WEB | — |
| `0x150B` | `0x950B` | 本机 → EMCU | 升级数据 | WEB | — |

### 9.2 地址规则（ICD 5.1）

两字节 `EQUIPMENT_ADDR`，线上大端、字节 1 在前：

```text
[0x00][0x00]  = EMCU
[x][0x00]     = SPU（x = 1..60），线上值 = x << 8
[x][y]        = USBOU（y 高半字节 = SPU 通道 1..3，低半字节 = 通道内编号 1..2）
```

代码里 `spu_addrs[]` 存的是**裸编号 x**，发请求时才左移 8 位。

### 9.3 故障位

| 对象 | 掩码 | 含义 |
|---|---|---|
| SPU_STATUS（表 25） | `0x4000` | 首字节 bit6：故障信息 |
| USBOU_STS（表 27） | `0x1F` | bit0-4：OV/UV/OV/OC/过温；bit5 禁用、bit6 限流不算故障 |

### 9.4 事务与重试

- `T1 = 1000 ms`，最多 2 次重传（最坏约 3 s）。
- 失败原因用 `emcu_tx_result` 区分：无客户端、无槽位、组帧失败、发送失败、超时、应答不可解析。
- 解析失败原因用 `emcu_parse_err_t`，日志里输出具体原因字符串。

---

## 10. 排障指南

### 10.1 关键日志

| 日志关键字 | 含义 | 下一步 |
|---|---|---|
| `state -> INIT` | 上电，等离散量 | 检查 data_daemon / `/tmp/emcu_disc.sock` |
| `state INIT for ... no discrete push` | 300 s 没有推送 | 检查 GPIO 独占、data_daemon 是否运行 |
| `state -> GROUND/INFLIGHT/LANDED` | 阶段迁移 | 对照 `flight.info` 的起飞/落地时间 |
| `first EMCU report received` | 首帧/重连 | 正常；随后 60 s 会做配置发现 |
| `wall clock jumped` | 系统时间被拨动 | 正常（网络对时），会自动重新对时 |
| `seal failed: retry in` | 封存失败，活动记录保留 | 查 shell 命令超时、磁盘满、挂载 |
| `seal timed out` | 存储线程卡死，命令被回收 | 查 mount / 磁盘 IO |
| `worker stalled` | 工作线程 900 s 无进展 | 对照线程名定位 |
| `package failed ... segment kept` | 打包失败，航段保留 | 查 tar/openssl 预算、磁盘空间 |
| `empty segment dropped` | 崩溃留下的空航段被清理 | 正常 |
| `log pull incomplete` | 日志没拉全，序号未推进 | 下次落地自动重试；持续出现查链路 |
| `log status query failed` | 0x1507 失败 | 看 `emcu_tx_reason_str` 的具体原因 |
| `device swapped at addr` | 同地址序列号变了 | 正常换件处理，索引已归零 |
| `upload failed` / `transfer stderr` | 上传失败 | 先看 stderr（认证/端口/权限/磁盘满） |
| `uplink wwan0_1 not ready` | 5G 未就绪 | 查模块拨号、`ip addr show wwan0_1` |
| `curl command too long` | 命令缓冲不足 | 检查远端目录/用户名长度 |
| `command timeout after` | shell 命令超预算被杀 | 查对应命令与挂载 |

### 10.2 常见现象排查路径

| 现象 | 可能原因 | 排查顺序 |
|---|---|---|
| WEB 状态一直 OFFLINE | 没有 0x3900 上报 | 1) `emcu_report_port` 抓包；2) 设备是否上电；3) 端口偏移是否正确 |
| 状态列表不更新 | 状态遍历卡住或地址不存在 | 看 `SPU status query failed`；确认 `max_spu_addr` 配置 |
| 落地后没有包 | 封存/打包失败或卡在窗口 | 看 `seal`、`package` 日志；确认 `land_done` |
| 包一直不上传 | 5G 不可用 / 地面服务器不可达 | 看 `uplink`；手工 `curl -v` 到地面服务器 |
| 记录文件不增长 | 分区未挂载 / 设备未上报 | `df -h`、看 `data2 not ready` |
| 地面数据太长 | 裁剪未生效 | 确认处于 GROUND、`pre_takeoff_s` 配置 |
| 航段越积越多 | 打包失败 / data2 不可用 | 看 `package retry`；检查磁盘空间与 tar |
| 功能测试失败 | 不在 GROUND / 离散量无效 / 5G 未就绪 | 读 `/run/test_result_EMCU` 的具体行 |

### 10.3 现场常用命令

```bash
# 看服务状态与最近日志
systemctl status usr-emcu
journalctl -u usr-emcu -n 200

# 看数据目录与空间
ls -l /mnt/data2/emcu_data/dev0/report/
ls -l /mnt/data2/emcu_flight/ /mnt/data2/emcu_archive/untreated/
df -h /mnt/data2 /mnt/data3

# 看 5G
ip addr show wwan0_1

# 看日志台账
cat /mnt/software/emcu_log_idx.cfg

# 看航次元信息
cat /mnt/data2/emcu_flight/*/flight.info
```

---

## 11. 建议阅读顺序与修改注意事项

### 11.1 阅读顺序

1. [emcu_daemon.h](include/internal/emcu_daemon.h) —— 宏、类型、API，先建立"词汇表"。
2. [emcu_collect.c](lib/emcu_daemon/emcu_collect.c) —— 最简单的 1 s 主线。
3. [emcu_state.c](lib/emcu_daemon/emcu_state.c) —— 阶段与命令模型。
4. [emcu_landing.c](lib/emcu_daemon/emcu_landing.c) —— 日志增量逻辑。
5. [emcu_store.c](lib/emcu_daemon/emcu_store.c) —— 落盘、封存、打包（最长，建议分三次读：记录 → 航段 → 打包）。
6. [emcu_upload.c](lib/emcu_daemon/emcu_upload.c) —— 上传与 5G 判定。
7. [emcu_test.c](lib/emcu_daemon/emcu_test.c) —— 测试如何复用生产路径。
8. [emcu_sys.c](lib/emcu_daemon/emcu_sys.c) —— 超时执行器（工具函数，最后看）。
9. [emcu_sched.c](lib/emcu_daemon/emcu_sched.c) —— 对时/发现/遍历，理解"谁在阻塞"。

### 11.2 修改时的硬性约束

| 约束 | 原因 |
|---|---|
| 不在 poll/main 线程做阻塞操作 | 会破坏 1 s 节拍与离线判定 |
| 新命令必须带代次校验 | 防止旧结果标记新命令完成 |
| 新增记录类型要同时改 `enum` 和 `s_record_paths[]` | 两处下标必须对应 |
| 新增目录要加入 `create_live_tree()` | 追加只写已存在的文件，缺文件会静默丢数据 |
| 航段/包名必须过清洗与校验 | 会拼进 shell 命令 |
| 先落盘再删原始数据 | 掉电安全 |
| 日志字符串保持英文 | 与 EMCU 侧/现场日志解析约定一致 |
| 注释用 UTF-8 | 与现有源码一致 |

### 11.3 常见扩展点

- **多台 EMCU**：改 `EMCU_MAX_EMCU`，配置逗号分隔 IP；端口自动按设备索引偏移，落盘自动分 `dev<N>/`。
- **更多 SPU**：调 `emcu_max_spu_addr`（上限 `EMCU_MAX_SPU`=60），状态轮询周期会随之变长。
- **换加密算法/密钥**：`EMCU_TAR_KEY`、`compress_and_encrypt_segment()` 与地面解包工具需同步修改。
- **换上传方式**：`emcu_upload_one_file()` 是唯一入口，测试与生产共用，改这里即可同时生效。

---

## 12. 附录：常量速查与术语表

### 12.1 常量速查（`emcu_daemon.h` / `emcu_icd.h`）

| 常量 | 值 | 含义 |
|---|---|---|
| `EMCU_MAX_EMCU` | 1 | 设计支持的 EMCU 台数 |
| `EMCU_MAX_SPU` | 60 | SPU 编号上限 |
| `EMCU_MAX_USBOU` | 360 | USBOU 数量上限 |
| `EMCU_DEFAULT_MAX_SPU` | 20 | 本机配置发现上限 |
| `EMCU_STATUS_POLL_PERIOD_S` | 2 | 状态槽位周期 |
| `EMCU_STATUS_ROUND_PAUSE_S` | 20 | 轮间暂停 |
| `EMCU_DISCOVER_DELAY_S` | 60 | 首帧后配置发现延迟 |
| `EMCU_STATUS_OFFLINE_REPORT_S` | 3 | 上报离线门限 |
| `EMCU_STATUS_OFFLINE_ATTEMPTS` | 3 | SPU 离线连续超时次数 |
| `EMCU_TIME_JUMP_S` | 2 | 墙钟跳变阈值 |
| `EMCU_WORKER_STALL_S` | 900 | 工作线程卡死门限 |
| `EMCU_SEAL_STALL_S` | 900 | 封存卡死门限 |
| `EMCU_INIT_WARN_S` | 300 | INIT 静默告警周期 |
| `EMCU_DISC_DEBOUNCE_NUM` | 10 | 去抖采样数（实际 11 次） |
| `EMCU_SEG_PENDING_MAX` | 8 | 单轮打包航段上限 |
| `EMCU_THREAD_STACK_SIZE` | 256 KB | 线程栈 |
| `EMCU_LOG_MAX_PER_REQ` | 30 | 单次日志拉取上限 |
| `EMCU_LOG_ENTRY_LEN` | 16 | 单条日志字节数 |
| `EMCU_CMD_TIMEOUT_COPY_S` | 60 | 复制/删除预算 |
| `EMCU_CMD_TIMEOUT_DEVICE_S` | 120 | 设备信息预算 |
| `EMCU_CMD_TIMEOUT_ARCHIVE_S` | 600 | 归档预算 |
| `EMCU_STATUS_FILE_WRITE_S` | 30 | 快照落盘最小间隔 |

### 12.2 术语表

| 术语 | 含义 |
|---|---|
| EMCU | 座椅电源控制器，本服务的数据源 |
| SPU | 座椅电源单元，EMCU 下挂设备 |
| USBOU | USB 输出单元，SPU 下挂设备 |
| 上报（report） | EMCU 主动发送的 `0x3900` 周期帧 |
| 事务（transaction） | 一次"请求 + 应答"，含超时与重传 |
| 活动记录树 | 当前航次正在写的 `emcu_data/dev<N>/` |
| 航段（segment） | 一次航次封存后的目录 `emcu_flight/<名>/` |
| 封存（seal） | 把活动记录树改名为航段并重建活动树 |
| 打包（package） | 航段 tar + 加密成 `.enc` 包 |
| 地面裁剪（trim） | 地面按 `pre_takeoff_s` 窗口滚动删除旧记录 |
| 代次（generation） | 命令/结果的版本号，用于丢弃迟到结果 |
| 故障位（mask） | SPU `0x4000`、USBOU `0x1F` |
| 恢复航段 | 掉电后由残留活动记录封存出的航段，`recovered=1` |

---

## 附：文档与代码的对应关系

本文件与七个源文件的注释一一对应，遇到细节可直接跳转：

- 采集节拍、到达时间戳、墙钟跳变 → [emcu_collect.c](lib/emcu_daemon/emcu_collect.c)
- 阶段迁移、命令/代次、看门狗 → [emcu_state.c](lib/emcu_daemon/emcu_state.c)
- 日志台账、增量窗口、换件 → [emcu_landing.c](lib/emcu_daemon/emcu_landing.c)
- 记录格式、封存、裁剪、打包、掉电恢复 → [emcu_store.c](lib/emcu_daemon/emcu_store.c)
- shell 超时执行器 → [emcu_sys.c](lib/emcu_daemon/emcu_sys.c)
- 功能测试触发与判定 → [emcu_test.c](lib/emcu_daemon/emcu_test.c)
- 5G 判定、curl 上传、双盘搬迁 → [emcu_upload.c](lib/emcu_daemon/emcu_upload.c)

> 若发现文档与代码不一致，以代码为准；建议同步更新本文件与对应注释。
