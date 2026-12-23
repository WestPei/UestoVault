# EMCU 后端服务理解

> 代码基线：`applications/lib/emcu_daemon`、`include/internal/emcu_daemon.h`（SVN r19734）
>
> 本文只讨论 EMCU 服务自身的线程模型、飞行状态、数据落盘、封存、打包和上传。ICD 的字段级编解码、WEB 状态表结构、sysapi 命令细节不在这里展开。

## ⁠1. ⁠三分钟速览

`emcu_run` 是座椅电源（EMCU）数据采集服务，入口是 `emcu_daemon_main()`。它主要做六件事：

1. 通过 UDP 与 EMCU 设备交互，接收 `0x3900` 周期上报，轮询 EMCU / SPU / USBOU 状态。
2. 接收 data_daemon 推送的四路离散量（WOW、ENG1、NSG、ENG2），判断地面/空中。
3. 把原始报文加上到达时间戳写入双盘（data2 主盘、data3 镜像）。
4. 地面待机时滚动裁剪，只保留起飞前窗口内的记录。
5. 落地后收集 EMCU / SPU 系统日志，等待 `post_landing_s`，封存为一个航段目录，再打包成 `.enc`。
6. 5G 可用时用 SFTP 上传 `data2/emcu_archive/untreated/` 中的 `.enc`，成功后移动到 `done/`；同一线程还负责地面功能测试。

几条设计主线：

| 主题 | 当前实现 |
|---|---|
| 飞行状态 | 只有 `GROUND` 和 `INFLIGHT`，默认单 EMCU 时含 main 共 10 个常驻线程 |
| 航段边界 | 落地瞬间置 `archive_pending`，由 `emcu_archive_task()` 线性完成“日志 → 等待 → 封存 → 打包” |
| 双盘 | data2 主盘、data3 镜像；上传只读 data2 的 `untreated/` |
| 记录 | 每条记录为 `[4B 时间戳][2B 长度][原始 UDP 帧]`，按设备放在 `devN/` 下 |
| 写入闸门 | `s_store_mutex` + `s_records_enabled`，只在封存搬移活动树的临界区关闸 |
| 掉电恢复 | 不靠标记文件。开机时活动树非空就封存，航段目录非空就打包 |
| 超时/重试 | 主流程不设额外的重试状态机；失败的封存保留活动树，失败的打包保留航段，下次开机或下次落地再处理 |

---

## ⁠2. ⁠服务边界与进程关系

`emcu_run` 由 `usr-emcu.service` 拉起，和 `data_daemon` 是两个独立进程，没有共享内存，也没有互相调用。唯一的数据耦合是四路离散量：GPIO 由 start 进程持有，data_daemon 每秒通过 Unix datagram socket 推送，`emcu_disc_task()` 接收后写入 `g_emcu.disc_vals[]`。

外部接口：

| 用途 | 方式 |
|---|---|
| EMCU 命令/响应 | 每个 EMCU 一个 UDP client，`emcu-serve` 线程收响应与上报 |
| EMCU 主动上报 | `0x3900`，收到时打上到达时间戳，放进该 client 的环形缓冲 |
| 离散量推送 | `emcu_disc.c` 监听 Unix datagram socket |
| WEB sysapi | `emcu_ipc.c` 的 Unix socket，由 `emcu-ipc` 线程服务 |
| WEB 状态推送 | `emcu_push.c` 的 Unix stream socket，由 `emcu-push` 线程服务 |
| SFTP 上传 | `curl` 的 SFTP 后端，`emcu-upload` 线程 |

---

## ⁠3. ⁠代码地图

| 文件 | 主要内容 |
|---|---|
| `emcu_main.c` | 配置加载、开机遗留数据恢复、client 创建、线程创建，最后进入状态机 |
| `emcu_flight.c` | `GROUND / INFLIGHT` 状态机与四路离散量去抖 |
| `emcu_report.c` | 1 s 周期：排空 `0x3900` 上报、落盘、发布状态、墙钟跳变检测、安排地面裁剪 |
| `emcu_archive.c` | 记录落盘、地面裁剪、日志拉取、封存、压缩加密、打包、归档线程 |
| `emcu_upload.c` | 5G/SFTP 上传、地面功能测试 |
| `emcu_sched.c` | 对时、设备发现、状态轮询（`emcu-ctrl` / `emcu-stts` 两条线程） |
| `emcu_disc.c` | 接收离散量推送，提供 `emcu_disc_get()` |
| `emcu_status.c` / `emcu_status_json.c` | 状态表、快照 JSON、状态落盘/推送 |
| `emcu_ipc.c` / `emcu_ipc_upgrade.c` | WEB sysapi 服务与升级命令 |
| `emcu_push.c` | WEB 状态推送服务 |
| `emcu_diag.c` | 配置解析、状态解析的诊断辅助 |
| `emcu_icd/*` | EMCU 报文编解码、client 收发与缓冲、调试转换 |
| `include/internal/emcu_daemon.h` | 公共宏、结构体、全局变量与各 `.c` 的函数声明（已按文件分组） |

### ⁠3.1. ⁠启动顺序

`emcu_daemon_main()` 的启动顺序是固定的：

```text
加载 emcu_* 配置
   ↓
emcu_status_init()
   ↓
emcu_flight_init()                  // state=GROUND，清 session，记 live_start_ts
   ↓
若 emcu_has_live_data()：            // 只看 data2 的活动树
    recovered=1，takeoff_ts=0，landing_ts=now
    emcu_seal_data(...)             // 遗留 live 树同步封存
    recovered=0
   ↓
emcu_pack_pending_segments()        // 把 emcu_flight/ 下遗留航段全部打包
   ↓
按逗号解析 emcu_ip，创建 UDP client
   ↓
创建常驻线程（serve、report、archive、ctrl、stts、upload、ipc、disc、push）
   ↓
主线程运行 emcu_flight_monitor_task()
```

两点要记住：

- **恢复发生在所有工作线程启动之前**，不存在边恢复边写数据的竞争。
- `emcu_has_live_data()` 只检查 `data2/emcu_data` 是否至少有一个非空记录文件；如果 data2 没挂载，即使 data3 有镜像也不会触发这条启动恢复分支。

---

## ⁠4. ⁠线程模型

### ⁠4.1. ⁠常驻线程

`EMCU_MAX_EMCU` 当前为 1。默认配置下，含 main 一共 **10 个线程**（`create_thread()` 创建的 9 个 + main）。如果以后配置多台 EMCU，每个 EMCU 会多一个 `emcu-serve`。

| 线程名 | 入口 | 节奏 | 主要职责 |
|---|---|---|---|
| （main） | `emcu_flight_monitor_task()` | 1 s | 四路离散量去抖，只做 `GROUND ↔ INFLIGHT` 状态切换 |
| emcu-serve | `emcu_client_serve()` | 事件驱动 | UDP 收发；响应交给调用方，`0x3900` 上报打时间戳入环形缓冲 |
| emcu-report | `emcu_report_task()` | 1 s | 排空 `0x3900`、落盘、更新状态、墙钟跳变、按周期裁剪、发布状态 |
| emcu-archive | `emcu_archive_task()` | 1 s 轮询 + 激活后线性执行 | 落地日志 → 等 `post_landing_s` → 封存 → 打包 |
| emcu-ctrl | `emcu_collect_control_task()` | 1 s | 对时、配置发现（会阻塞的协议事务在这里） |
| emcu-stts | `emcu_collect_status_task()` | 2 s/槽位 + 20 s 轮间暂停 | EMCU 状态与 SPU 状态轮询 |
| emcu-upload | `emcu_upload_test_task()` | 1 s | 先跑功能测试；否则 5G 可用就上传 untreated 中的 `.enc` |
| emcu-ipc | `emcu_ipc_task()` | 阻塞等待 | WEB sysapi Unix socket 服务 |
| emcu-disc | `emcu_disc_task()` | 阻塞收包 | 接收离散量推送 |
| emcu-push | `emcu_push_task()` | 阻塞等待 | WEB 状态推送 Unix socket 服务 |

所有工作线程都是 detached，栈大小 `EMCU_THREAD_STACK_SIZE = 256 KB`。

### ⁠4.2. ⁠线程拓扑

```mermaid
flowchart TB
    MAIN["emcu_daemon_main<br/>配置 / 启动恢复 / 建线程"]
    MAIN --> FLIGHT["main: emcu_flight_monitor_task<br/>GROUND ↔ INFLIGHT"]
    MAIN --> SERVE["emcu-serve × dev_cnt<br/>UDP 收包 / 上报入环"]
    MAIN --> REPORT["emcu-report<br/>1 s 排空 + 落盘 + 裁剪调度 + 状态发布"]
    MAIN --> ARCHIVE["emcu-archive<br/>日志 → 等待 → 封存 → 打包"]
    MAIN --> CTRL["emcu-ctrl<br/>对时 / 配置发现"]
    MAIN --> STTS["emcu-stts<br/>2 s 状态查询"]
    MAIN --> UPLOAD["emcu-upload<br/>上传 + 功能测试"]
    MAIN --> IPC["emcu-ipc<br/>WEB sysapi"]
    MAIN --> DISC["emcu-disc<br/>离散量推送"]
    MAIN --> PUSH["emcu-push<br/>WEB 状态推送"]

    DISC -->|"四路离散量 1 Hz"| FLIGHT
    SERVE -->|"0x3900 + 到达时间戳"| REPORT
    REPORT -->|"记录"| DATA["emcu_data<br/>data2 + data3"]
    REPORT -->|"archive_pending"| ARCHIVE
    ARCHIVE -->|"封存 rename"| SEG["emcu_flight/段"]
    ARCHIVE -->|"tar + openssl"| ENC["emcu_archive/untreated/*.enc"]
    UPLOAD -->|"读取 untreated / 移到 done"| ENC
    UPLOAD -->|"SFTP"| GROUND["地面服务器"]
```

### ⁠4.3. ⁠共享状态与锁

| 字段 / 对象 | 谁写 | 谁读 | 说明 |
|---|---|---|---|
| `g_emcu.state` | flight monitor | report、archive、upload/test 等 | 只有 `EMCU_ST_GROUND` / `EMCU_ST_INFLIGHT` |
| `g_emcu.archive_pending` | flight 置 1；archive 清 0 | report、archive | 标记一个航段待收尾 |
| `g_emcu.landing_mono_ts` | flight（落地） | archive | `CLOCK_MONOTONIC` 秒，用于等待 `post_landing_s` |
| `g_emcu.trim_blocked` | report 置 1；seal 成功清 0 | report/trim | 墙钟跳变后暂时停止裁剪 |
| `g_emcu.live_start_ts` | 启动、seal | trim | 当前活动树的时间下界 |
| `g_emcu.session.*` | flight / archive / main 恢复 | archive / flight.info | `id`、`takeoff_ts`、`landing_ts`、`seal_ts`、`recovered` |
| `g_emcu.dev[i].report_seen`、`sync_done`、`discover_due_s` | report / flight / ctrl | 多条线程 | 每台 EMCU 的通信与调度状态 |
| `g_emcu.dev[i].log_quality` | archive | `flight.info` | 0 未上报 / 1 完整 / 2 有失败 |
| `s_store_mutex` | 记录写入、裁剪、seal | 同上 | 保护活动树写入与搬移的互斥 |
| `s_records_enabled` | 只在 seal 的搬移临界区关/开 | 记录写入 | 关闸窗口内记录被丢弃并返回 OK |
| `s_packing_list` / `s_packing_mutex` | archive 打包流程 | upload | 记录正在加密的包名，防止上传半成品 |

---

## ⁠5. ⁠飞行状态机

### ⁠5.1. ⁠输入与去抖

四路离散量按索引对应：

| 索引 | 名称 |
|---|---|
| 0 | WOW |
| 1 | ENG1 |
| 2 | NSG |
| 3 | ENG2 |

`emcu_disc_task()` 收到推送后把值写到 `g_emcu.disc_vals[]`，并把 `g_emcu.disc_recv` 置为 1。`emcu_flight_monitor_task()` 每秒读取一次：

- 每路各有一对 `valid[] / invalid[]` 计数，状态 `status[]` 初值是 `DISC_UNKNOWN`。
- 收到非 0 值：`valid++`、`invalid=0`；连续有效计数 `> EMCU_DISC_DEBOUNCE_NUM`（10）才变成 `DISC_VALID`。
- 收到 0 值：`invalid++`、`valid=0`；连续无效计数 `> 10` 才变成 `DISC_INVALID`。
- 任何一路还是 `UNKNOWN` 时，本秒只 `sleep(1)` 继续等，不改变状态。真正判定后重新计数，必须再过 11 个样本才切换。
- 四路都已知后：全部 `VALID` = 地面；任意一路 `INVALID` = 空中。

> 没有收到过任何离散量推送（`disc_recv == 0`）时，状态保持 `GROUND`，不会发生转换。

### ⁠5.2. ⁠状态转移

```mermaid
stateDiagram-v2
    [*] --> GROUND: 启动
    GROUND --> INFLIGHT: 四路均已知且任一路 INVALID
    INFLIGHT --> GROUND: 四路均已知且全部 VALID
```

**GROUND → INFLIGHT（起飞）**

- `session.takeoff_ts = time(NULL)`
- `session.id++`
- `session.landing_ts = 0`
- `session.seal_ts = 0`
- `session.recovered = 0`
- 每台设备的 `sync_done = 0`，让 ctrl 线程重新对时
- `state = EMCU_ST_INFLIGHT`

**INFLIGHT → GROUND（落地）**

- `session.landing_ts = time(NULL)`
- `landing_mono_ts = CLOCK_MONOTONIC 秒`
- `archive_pending = 1`
- `state = EMCU_ST_GROUND`
- 此时不直接做封存，收尾工作全部交给 `emcu-archive`

**启动时** `emcu_flight_init()` 无条件把状态置为 `GROUND`。若实际上电时已经在空中，会在四路离散量确定后按“任一路 INVALID”进入 `INFLIGHT`，这时 `takeoff_ts` 是检测到起飞的时刻。

### ⁠5.3. ⁠一次正常航段

```text
上电/上一航段结束
  → GROUND
      ├─ report 持续写 emcu_data
      └─ 每 pre_takeoff_s 做一次地面滚动裁剪
  → 起飞: INFLIGHT
      ├─ report 继续写 emcu_data（不裁剪）
      └─ ctrl/stts 继续查询并落盘
  → 落地: GROUND，archive_pending=1
      → emcu-archive:
          1. 拉取 EMCU/SPU 日志
          2. 等到 landing_mono_ts + post_landing_s
          3. emcu_seal_data()：live → 航段，重建 live
          4. emcu_pack_pending_segments()：航段 → .enc
          5. archive_pending=0
  → 地面等待：回到 GROUND 的裁剪节奏
  → upload 在后台持续检查 untreated，独立完成上传
```

### ⁠5.4. ⁠边界与注意点

- 归档任务运行期间，**不会因为 `archive_pending` 而阻止起飞状态切换**。如果在归档还没完成时离散量再次变为空中，状态会直接变 `INFLIGHT`，归档仍按当前 `landing_ts` 完成。正常使用应等归档结束再进入下一航段。
- `archive_pending` 是在归档任务最后一步清零的，即使中间 seal/pack 失败也会清。失败后不会在当前着陆周期内循环重试；等下一次进入归档流程或重启时再处理。
- `emcu_report_task()` 的裁剪只在 `state == GROUND && !archive_pending` 时计时；其他状态会不断把 `trim_ticks` 清零。
- 一旦墙钟跳变超过 `EMCU_TIME_JUMP_S`（2 s），report 线程会把所有设备的 `sync_done` 清零（让 ctrl 重新对时），并置 `trim_blocked=1`。裁剪会暂停，直到某次 `emcu_seal_data()` 成功并重建 live 树时，archive 线程把 `trim_blocked` 清零。

---

## ⁠6. ⁠上报与查询数据流

### ⁠6.1. ⁠`0x3900` 周期上报

`emcu_client_serve()` 收到 `0x3900` 时记录到达时间 `recv_ts`，把帧放入该 client 的环形缓冲。`emcu_report_task()` 每秒排空：

```c
while (emcu_client_report_recv(dev->client, buf, &len, &recv_ts) == OK) {
    emcu_store_record_ts(EMCU_REC_REPORT, i, buf, len, recv_ts);
    emcu_status_report_update(i, buf, len, recv_ts);
}
```

- 上报记录类型：`EMCU_REC_REPORT` → `report/emcu_report.dat`
- 时间戳用的是**到达时间戳**，不是写盘时 `time(NULL)`。
- 如果本次有上报，report 会判断是否首次上报/重连：
  - `dev->report_seen` 默认 0；首次置 1
  - `sync_done=0`，让 ctrl 安排对时
  - `discover_idx=0`，`discover_due_s=last_ts + EMCU_DISCOVER_DELAY_S (60)`
  - 如果两次上报间隔超过 `EMCU_STATUS_OFFLINE_REPORT_S`（3 s），也按重连处理
- 没收到上报的 tick 只 continue：不落盘、不改 `last_report_s`。

### ⁠6.2. ⁠状态轮询（emcu-ctrl / emcu-stts）

**emcu-ctrl** 每秒循环，每台已经上报过（`report_seen`）的设备：

- `sync_done == 0` 时调用 `sync_device_time()`，成功才把 `sync_done = 1`；失败下秒继续。
- `run_device_discovery()` 按 `discover_due_s` 安排配置发现（首次上报后延迟 60 s），配置结果会用于发现 SPU/USBOU 地址并更新状态表。

**emcu-stts** 按“时间槽位”轮询：

- 每槽位 `EMCU_STATUS_POLL_PERIOD_S`（2 s）。
- 第一槽查 EMCU 状态，之后从 1 到 `min(cfg.max_spu_addr, EMCU_MAX_SPU)` 查 SPU。
- 默认 `max_spu_addr = 20` 时，一轮是 `2 + 20*2 + 20` = **62 s**（末尾 `EMCU_STATUS_ROUND_PAUSE_S=20 s` 的轮间暂停）。
- 响应通过 `emcu_store_record()` 落盘，并更新 `emcu_status_*` 状态表；`emcu_status_publish()` 负责生成/发布 WEB 状态快照（report 每秒调用一次）。

### ⁠6.3. ⁠落地日志收集

落地后由 `emcu_archive_task()` 调用 `emcu_collect_device_logs()`：

1. 先 `sleep(1)`，然后遍历 `g_emcu.dev[]`，只处理 `report_seen` 的设备（没上报过的设备视为未上电）。
2. 每台设备从 `i=0` 到 `i=spu_cnt`：`i==0` 是 EMCU 自己，其余是已发现的 SPU 地址。
3. 对每个地址：
   - 发日志状态查询（`0x1507`）拿 `current_log_number`、`prev_log_entry`；
   - `pull_log_data()` 增量拉取日志（`0x1505`），每包最多 `EMCU_LOG_MAX_PER_REQ`（30）条；
   - 每个地址处理完 `sleep(1)`。
4. 全部地址结束后把每台设备的 `log_quality` 写回 `g_emcu.dev[].log_quality`：0=未上报，1=完整，2=有失败。之后 seal 时写进 `flight.info` 的 `logQualityN=`。

**日志索引持久化**

- 文件：`/mnt/software/emcu_log_idx.cfg`，每行 `地址(hex) 序列号(hex) 索引`。
- 成功完整拉取后，才把对应地址的索引推进到当前最新；中途失败保留旧索引，下次落地重试同一段。
- 若同一地址的序列号变了（设备更换），`emcu_log_idx_refresh()` 会把索引重置为 0。
- 若当前索引等于旧索引，表示该设备没有新日志，直接返回。
- 若旧索引大于当前索引（设备重启/回卷），或没有旧索引、差值超过环形缓存容量，则拉取当前可保留的整段。
- 所有收到的日志状态和日志数据帧都会写进 live 树：`logstatus/log_status.dat`、`logstatus/log_data.dat`，按设备在 `devN/`。

### ⁠6.4. ⁠落地后等待窗口

日志收集完成后，archive 线程以**单调时钟**等待：

```text
deadline = g_emcu.landing_mono_ts + cfg.post_landing_s
while now_monotonic < deadline: sleep(1)
```

如果日志收集本身已经超过这个 deadline，等待循环立刻结束。等窗口结束后才 `emcu_seal_data()`。

---

## ⁠7. ⁠存储布局、裁剪、封存与打包

### ⁠7.1. ⁠目录结构

data2 与 data3 有相同的结构，data2 是主盘和上传源，data3 是镜像：

```text
/mnt/data2/emcu_data/dev0/
    report/emcu_report.dat        // 0x3900 周期上报
    report/emcu_status.dat        // EMCU 状态记录
    spu/spu_status.dat
    usbou/usbou_status.dat
    config/config_info.dat
    logstatus/log_status.dat
    logstatus/log_data.dat

/mnt/data2/emcu_flight/<tail>_<YYYYmmddHHMMSS>/   // 封存后的航段
/mnt/data2/emcu_archive/untreated/<segment>.enc   // 待上传
/mnt/data2/emcu_archive/done/<segment>.enc        // 已上传
```

data3 下 `emcu_data`、`emcu_flight`、`emcu_archive` 是同样的镜像结构。`emcu_flight` 的段名由 `cfg.tail`（默认 `EMCU`）和 `session.landing_ts` 组成；掉电恢复的段用恢复时刻作为 `landing_ts`，在 `flight.info` 中 `recovered=1`。

### ⁠7.2. ⁠记录格式与路径

每个文件是连续的二进制记录：

```text
+----------------+----------------+----------------------------+
| 4 字节 Unix 时间 | 2 字节帧长度     | frame_len 字节原始 UDP 帧     |
| big-endian     | big-endian     |                            |
+----------------+----------------+----------------------------+
```

- 每条记录的路径前缀是 `dev<N>/`，由 `emcu_store_record_ts(kind, dev, frame, len, ts)` 写入。
- `emcu_record_name(kind)` 决定相对文件名（见 6.1）。
- `append_record()` 每次 `fopen(..., "ab")`，先 `ensure_directory()` 创建父目录。记录写入失败只打日志，不影响报告线程继续运行。

### ⁠7.3. ⁠写入闸门与挂载判断

- `disk_is_mounted("/mnt/data2")` 通过比较挂载点和 `/` 的 `st_dev` 判断，避免 rootfs 上恰好存在同名空目录时误认为分区已挂载。
- `emcu_store_record_ts()` 在 `s_store_mutex` 内：
  - 若 `s_records_enabled == 0`，直接返回 OK，**丢弃这条记录**（不是报错）；
  - 主盘挂载就写 data2，镜像挂载就写 data3；
  - 没挂载的那个盘只在状态从有变无的第一次打一条 warn（`s_disk_skip_logged[]`）。
- `s_records_enabled` 只在 `emcu_seal_data()` 的“搬移活动树 + 重建空树”那段临界区置 0，封锁时间很短；report 线程在这期间仍会排空 ring、更新状态表，只是不把记录写进活动树。
- 正常启动时没有 `store_init()` 预建活动树；第一次写入按需建目录/文件。每次 seal 后用 `create_live_tree()` 在两块已挂载盘上建立空的活动文件骨架。

### ⁠7.4. ⁠地面滚动裁剪

触发位置：`emcu_report_task()` 每 1 s 累计，每 `pre_takeoff_s`（默认 300 s）调用一次 `emcu_trim_ground_data()`。

`emcu_trim_ground_data()` 的条件和窗口：

- 必须在 `GROUND`，不能有 `archive_pending`，不能 `trim_blocked`；否则直接返回。
- 窗口：`[now - pre_takeoff_s, now]`；如果 `live_start_ts`（开机或上次 seal 成功的时间）更新，则窗口下界取 `live_start_ts`，也就是最多保留有效采集时间。
- 只裁剪四类记录：`EMCU_REC_REPORT`、`EMCU_REC_SPU`、`EMCU_REC_USBOU`、`EMCU_REC_EMCUSTATUS`（配置、日志状态、日志数据不参与地面裁剪）。
- 对每个设备、每个文件、每个已挂载盘分别 `trim_record_file()`：边读边写 `.tmp`，只保留时间戳在窗口内的完整记录；失败时原文件不动，成功后 `rename()` 覆盖原文件。锁 `s_store_mutex`。

### ⁠7.5. ⁠封存 `emcu_seal_data()`

```mermaid
flowchart TD
    A["emcu_seal_data(name)"] --> B{"data2 已挂载?"}
    B -- 否 --> R1["WARN 并返回 ERROR"]
    B -- 是 --> C{"活动树有 record?"}
    C -- 否 --> R2["return OK，name 为空"]
    C -- 是 --> D["按 tail + landing_ts 生成段名<br/>创建两盘 segment 目录"]
    D --> E["锁 s_store_mutex<br/>s_records_enabled = 0"]
    E --> F["把两盘 live 记录 rename 到 segment<br/>重建 live 空树，更新 live_start_ts"]
    F --> G["s_records_enabled = 1<br/>解锁"]
    G --> H["依次附加 bsp.log / device.data /<br/>alarm_history / flight.info"]
    H --> I["返回段名，archive 线程继续 pack"]
```

细节：

- 段目录下有 `devN/` 的五类子目录：`report`、`spu`、`usbou`、`config`、`logstatus`。`move_live_tree()` 逐个 `(dev, record kind)` 将活动树文件 `rename` 到段内；源文件不存在时在段内建一个空占位，保证结构一致。
- 封存时附加：
  - `/var/log/rsyslog/platform/bsp.log` → `bsp.log`
  - `readFactoryData; readDeviceSoftInfo` 的输出 → `device.data`
  - `/var/log/alarm_history` → `alarm_history`
  - `flight.info`
- `flight.info` 字段：`tailNumber`、`devCnt`、`takeoffTime`、`landingTime`、`preTakeoffS`、`postLandingS`、`recovered`，以及每个设备的 `logQualityN`。
- 附件复制和 `flight.info` 写入失败只打 WARN，不影响记录被归档；数据2成功时才尽量镜像到 data3。封存成功后 `session.seal_ts = now`，`trim_blocked = 0`。函数返回 OK 且 `name` 非空表示确实封存了一个航段；如果没有数据，`name` 为空。
- 封存失败时 live 保留；archive 线程记录 `seal failed: live records kept`，随后仍会尝试 `pack`，然后清零 `archive_pending`。

### ⁠7.6. ⁠打包 `emcu_pack_pending_segments()` / `package_segment()`

`emcu_pack_pending_segments()` 在启动恢复和每次 archive 流程末尾各调用一次：

1. 需要 data2 已挂载；按需 `ensure_directory()` 建立 `emcu_flight`、`emcu_archive/untreated`、`done`（data3 已挂载时也建镜像目录）。
2. 遍历 `/mnt/data2/emcu_flight/` 的合法段名。名字只允许字母、数字、`-`、`_`，目录结构为 `tail_YYYYmmddHHMMSS`。
3. 对每个段调用 `package_segment(name)`，任何一个失败就返回 ERROR 并停止本轮；剩下的段留到下次启动/下次落地再打包。

`package_segment()`：

- 如果 data2 的 `untreated/<name>.enc` 已经存在，认为上次已经打完包，直接删段（`remove_segment()`）并返回 OK，不重新压缩。
- 若段内没有任何非空记录，删掉空段并 WARN。
- 把包的 basename 加入 `s_packing_list`；`emcu_is_packing()` 让 upload 跳过正在写的包。
- `compress_segment()`：
  - `tar -zcf <untreated>/.emcu_stage.tar.gz -C <segment> .`
  - `openssl aes-256-cbc -md md5 -salt -k EMCU_TAR_KEY -in ... -out <untreated>/.emcu_stage.part`
  - `flush_file(.part)`（fsync），`rename(.part → <name>.enc)`，对 untreated 目录 fsync；清掉临时文件。
  - 临时文件名不含 `enc` 后缀，不会被上传线程选中。
- data3 已挂载时用 `cp` 把 `.enc` 镜像到 data3 的 untreated；镜像失败只 WARN，不阻止 data2 的包生效。
- 最后删除两盘的该段目录，再检查 `bsp.log`、`device.data` 是否在段中，并输出包含/缺失日志。只有 `compress_segment()` 成功才走到删段这一步。

---

## ⁠8. ⁠掉电恢复模型

没有 marker 文件，也不需要记“上次做到哪一步”。每次启动只看文件系统现场：

| 掉电时现场 | 启动行为 |
|---|---|
| 飞行/地面采集过程中，活动树有记录 | `emcu_has_live_data()` 为真 → `recovered=1`、`takeoff_ts=0`、`landing_ts=now` → `emcu_seal_data()` 封成恢复段（段名用恢复时刻）→ `recovered=0` |
| 封存过程中（live 和 segment 同时存在） | 启动先封存 live 残留（会多出一个 recovered 恢复段），之后 `emcu_pack_pending_segments()` 处理所有遗留 segment |
| 打包过程中（`emcu_flight` 有段，无 `untreated/*.enc`） | 启动的 `emcu_pack_pending_segments()` 重新打这个段 |
| 已经打包，等待上传 | `.enc` 还在 `untreated/`，`emcu-upload` 照常尝试上传 |
| 正常启动、没有 live | 不封存，`state=GROUND`；只尝试 pack 启动前残余的段 |

几点补充：

- 启动恢复使用当前进程的 `session.landing_ts=time(NULL)` 作为段命名时间，并将 `recovered=1` 写入 `flight.info`；`session.takeoff_ts=0`。
- 启动时 `emcu_pack_pending_segments()` 不管有没有 live 都会执行，因此“只有段、没有活树”的遗留一定会被看到。
- `emcu_has_live_data()` 只看 data2 是否有非空记录文件；data2 未挂载时不会走 live 恢复。
- 段名固定，重复打包不会产生多个同名不同内容的文件（`untreated/<name>.enc` 存在时直接清理段）。

---

## ⁠9. ⁠上传与地面功能测试

### ⁠9.1. ⁠上传主循环

`emcu_upload_test_task()` 与飞行状态无关，始终每秒循环：

```text
if emcu_function_test() != 0:    // 真地面测试占用了本 tick
    sleep(1); continue
if cfg.remote_ip 非空 && emcu_check_uplink()==OK:
    upload_data_files(EMCU_UNTREATED0)
sleep(1)
```

- `emcu_check_uplink()` 检查 `wwan0_1`：socket 能建、IFF_UP、能取到地址，三步都过才 OK。
- 上传读取 **data2** 的 `emcu_archive/untreated/`，不读 data3 的 untreated。
- 只处理文件名最后三个字符为 `enc` 的条目，且 `emcu_is_packing(name)` 必须为 false。
- `emcu_upload_data_file(path)`：
  - 密码含单引号（会破坏 `curl -u 'user:pass'` 的单引号引用）时直接报错拒绝。
  - `remote_dir` 去掉前导 `/`，非空时补尾 `/`。
  - 拼出 `curl -sS -k -u 'user:pass' -T <文件> sftp://ip:port/<dir> 2> /tmp/emcu_curl.err`，用 `runShell()` 执行。
  - 失败会读取 `/tmp/emcu_curl.err` 的内容到日志，然后 unlink。
- 上传成功后，尝试把文件从 `untreated` 移到 `done`：data2 和 data3 各执行一次 `rename()`；至少一次成功就算移动成功。若两次都失败则记录错误并中止本轮。
- 一个文件失败就 `break` 当前遍历，下一个 1 s 再重试；没有单独的重试计时器或状态机。
- 包在打包中出现的 `.enc` 即使被读到也会被 `emcu_is_packing()` 跳过，所以不会上传半成品。

### ⁠9.2. ⁠地面功能测试

触发文件：`/run/test_start_EMCU`；结果文件：`/run/test_result_EMCU`。`emcu_upload_test_task()` 每秒先调用 `emcu_function_test()`，如果它返回非 0，这一秒的上传就跳过。

`emcu_function_test()` 是同步的（在 upload/test 线程里执行），大致流程：

1. 没有触发文件立刻返回 0；有触发文件但 `pgrep -f start-functions-test.sh` 找不到脚本时，删触发文件并返回 0。
2. 打开结果文件，检查四路离散量是否都存在且为有效值；再检查 5G 模块是否就绪。不满足就写失败结果。
3. `sleep(20)`（`TEST_REPORT_WINDOW_S`）观察上报：比较每个设备的 `emcu_status_report_info()` 时间/seen 与 `data2/.../emcu_report.dat` 大小，若 seen 没更新或无新上报则失败。
4. 在 `/run` 用 4 块 × 1024 字节生成一个 `TEST_<tail>_<YYYYmmddHHMMSS>.enc` 文件，调用同一个 `emcu_upload_data_file()` 上传，成功后删除临时文件。
5. 把 `EMCU Functions Test SUCCESS/FAIL` 与结束标记写入结果文件、删除触发文件、关闭结果文件并返回 1。写结果文件和日志使用同一份 `test_result_output()` 文本。

---

## ⁠10. ⁠配置与关键常量

配置项由 `emcu_daemon_main()` 用 `getDeviceConfig()` 从本地配置读取，缺失时使用默认值。主要配置键为 `emcu_*`，飞机尾号使用 `GCONFIG_FLIGHT_TAIL`。

| 配置 / 宏 | 默认 | 说明 |
|---|---:|---|
| `emcu_ip` (`EMCU_DEFAULT_IP`) | `172.16.0.5` | 逗号分隔，最多 `EMCU_MAX_EMCU`（当前 1）台 |
| `emcu_port` | `9110` | EMCU 命令端口 |
| `emcu_resp_port` | `9111` | 本机响应端口，第 N 台加 N |
| `emcu_report_port` | `9120` | 本机 `0x3900` 上报端口，第 N 台加 N |
| `emcu_max_spu_addr` | `20` | 状态轮询的 SPU 地址上限，受 `EMCU_MAX_SPU` 限制 |
| `emcu_maint_log` | `0` | 维护日志开关 |
| `emcu_pre_takeoff_s` | `300` | 地面滚动窗口/裁剪周期 |
| `emcu_post_landing_s` | `60` | 落地后等待窗口 |
| `emcu_remote_ip` | 空 | 空则不上传 |
| `emcu_remote_port` | `22` | SFTP 端口 |
| `emcu_remote_user` / `emcu_remote_password` | `admin` / `admin` | SFTP 登录 |
| `emcu_remote_dir` | 空 | 远端目录，可带前导 `/` |
| 飞机尾号（`GCONFIG_FLIGHT_TAIL`） | `EMCU` | 航段名、`TEST_` 文件名使用 |

常用宏：

| 宏 | 值 | 含义 |
|---|---:|---|
| `EMCU_DISC_NUM` | 4 | 四路离散量 |
| `EMCU_DISC_DEBOUNCE_NUM` | 10 | 去抖阈值（连续超过 10 个样本才翻状态） |
| `EMCU_TIME_JUMP_S` | 2 | 墙钟跳变阈值（秒） |
| `EMCU_DISCOVER_DELAY_S` | 60 | 首次上报到配置发现的延迟 |
| `EMCU_STATUS_OFFLINE_REPORT_S` | 3 | 上报间隔超过它即按重连处理 |
| `EMCU_STATUS_POLL_PERIOD_S` | 2 | 状态查询槽位 |
| `EMCU_STATUS_ROUND_PAUSE_S` | 20 | 状态轮询轮间暂停 |
| `EMCU_THREAD_STACK_SIZE` | 256 KB | 工作线程栈 |
| `EMCU_SEG_NAME_MAX` | 64 | 段名缓冲长度 |
| `EMCU_BSP_LOG_SRC` | `/var/log/rsyslog/platform/bsp.log` | BSP 日志来源 |
| `EMCU_ALARM_HISTORY_SRC` | `/var/log/alarm_history` | 告警历史来源 |

`emcu_report_task()` 里还有一个局部变量 `trim_period = cfg.pre_takeoff_s`；为 0 时回退到 300，避免配置文件写成 0 导致每 tick 都裁剪。

---

## ⁠11. ⁠排障入口

| 现象 | 先看什么 |
|---|---|
| 状态一直 `GROUND` | `g_emcu.disc_recv` 是否置位；四路离散量的去抖计数是否还在 UNKNOWN；`emcu_disc_task` 是否收到 data_daemon 的推送 |
| 没有产生记录 | `data2` / `data3` 是否挂载（比较 `st_dev` 的 `disk_is_mounted`）；日志里是否有 `record write skipped: ... not mounted`；是否恰好在 seal 的 `s_records_enabled=0` 窗口 |
| 地面文件不减 | 是否在地面、是否还有 `archive_pending`、是否 `trim_blocked`；裁剪周期是 `pre_takeoff_s`，不是每 tick 都跑 |
| 落地后不打包 | 看 `landing archive start`、`landing log collection done`；日志拉取慢时会推迟到 `post_landing_s` 之后；再看 `seal failed: live records kept` 或 `package failed: ... segment kept` |
| 包没有上传 | `emcu_remote_ip` 是否为空；`wwan0_1` 的地址/UP 状态；`/mnt/data2/emcu_archive/untreated` 是否存在；文件名是否以 `enc` 结尾；有没有 `emcu_is_packing` 跳过；是否在 `done/` |
| 包一直留在 untreated | `curl upload failed` 和 `/tmp/emcu_curl.err` 的内容；远程用户/密码/目录；远端 SFTP 是否可用 |
| 每次落地日志重复或漏拉 | `/mnt/software/emcu_log_idx.cfg` 的 `(addr, serial, index)`；设备序列号是否变化；上次拉取是否中途失败（索引未推进） |
| 重启多出一个 recovered 段 | 正常掉电恢复现象：`flight.info` 的 `recovered=1`，段名时间为恢复时刻 |
| 功能测试不执行/失败 | 触发文件 `/run/test_start_EMCU` 是否存在、脚本 `start-functions-test.sh` 是否在跑；四路离散量是否全有效；5G 是否就绪；结果文件 `/run/test_result_EMCU` |

常用日志关键词：

```text
state -> GROUND / INFLIGHT
leftover live records found at boot, sealing them
landing archive start
landing log collection start / done
seal done: <segment>
seal failed: live records kept
package failed: <name>, segment kept
pending segments left
record write skipped: /mnt/data2 not mounted
ground trim skipped: wall clock jumped, data kept until next seal
upload begin / upload failed / curl upload failed
```

---

## ⁠12. ⁠推荐阅读顺序

1. `emcu_main.c`：先建立“谁先启动、谁建谁、主线程驻留在哪”的概念。
2. `emcu_flight.c`：状态只有两个，确认四路离散量和 `archive_pending` 的来源。
3. `emcu_report.c`：把 `0x3900`、1 s 报告线程、裁剪调度、时钟跳变串起来。
4. `emcu_archive.c`：按 `emcu_archive_task()` → `emcu_seal_data()` → `package_segment()` → 日志拉取函数 的顺序看。
5. `emcu_upload.c`：最后看上传和功能测试，它与状态机完全解耦。
6. 需要追协议时再看 `emcu_sched.c`、`emcu_icd/*`、`emcu_status*.c`；需要看 WEB/升级时再看 `emcu_ipc*` / `emcu_push.c`。
