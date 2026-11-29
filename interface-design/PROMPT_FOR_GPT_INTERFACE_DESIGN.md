# 给 GPT 的接口设计任务书：Collie MC ↔ 大脑 / 小脑导航 / 跟随

> 目标：设计一份**可评审、可实现、可测试**的接口文档，不是把现有 T1/产品文档再抄一遍。
>
> 复用仓库：`https://github.com/bgzou/motion-runner-arch-review-20261122`  
> 不新建仓库、不重传 V1.3；只读取现有路径。
>
> 在线输入（本仓库）：
> - 本接口设计 Stage 1 v2：`https://raw.githubusercontent.com/bgzou/motion-runner-arch-review-20261122/main/interface-design/00_INTERFACE_SCOPE_AND_MATRIX_v2.md`
> - 本接口设计审阅：`https://raw.githubusercontent.com/bgzou/motion-runner-arch-review-20261122/main/interface-design/REVIEW_INTERFACE_STAGE1_V2.md`
> - 内部算法 API 附录草案：`https://raw.githubusercontent.com/bgzou/motion-runner-arch-review-20261122/main/interface-design/APPENDIX_A_INTERNAL_API_OUTLINE.md`
> - N 原文：`https://raw.githubusercontent.com/bgzou/motion-runner-arch-review-20261122/main/interface-design/input/follow_nav_interface_v1.0.md`
>
> N 原文是一套 **Python 内部算法 API**（ReID/GridMap/Twist/plan/follow/execute），**不是系统级接口文档**；只作为内部算法合同参考，不能直接当 MC 外部接口。冲突见 §2.1。

---

## 0. 一句话目标

**把“大脑怎么下任务、平台怎么仲裁、小脑导航/跟随怎么拿控制权、MC 怎么执行/回报、故障怎么收口”定义成一套边界清晰的接口合同。**

核心不是“多几个 Topic”，而是：

- 大脑**不直连** MC；
- 任务型动作与连续速度是**两个指令面**；
- 导航/跟随必须通过 `set_input_source + velocity` 驱动 MC；
- MC 只通过 `McCommonState` 向上回报；
- `TaskState / FollowState / NaviState / McCommonState / SystemState` 各有唯一 owner；
- 取消、抢占、超时、目标丢失、急停都有明确责任方。

---

## 1. 输入与权威顺序

按以下顺序读取/裁决：

1. 现有 GitHub 仓库：
   - `architecture/architecture-design.md`（§3.6.4/§3.6.5 接口表；§3.8.1 场景 A 的 follow/nav 调用链）
   - `architecture/task-engine-and-state-machine.md`（§5.7 IF-TS-01/03/11/14/15；TaskState/FollowState/NaviState）
   - `architecture/security-module-architecture.md`（IF-SEC-01/02/03/06；E_STOP 权威）
   - `v1.3/merged/Collie_MC_V1.3_Full_D0-D16_50Hz.md`（MC 内部边界、50Hz/200Hz/ZOH、P0）
   - `v1.3/REVIEW_V1.3.md`
   - `v1.3/ADR-25_策略频率50Hz.md`
2. N 原文：`interface-design/input/follow_nav_interface_v1.0.md`（23,649 bytes，501 行）：定位为**小脑跟随/导航内部算法 API**，不是外部系统接口；只用于数据类型、算法边界和 §2.1 的冲突检查。必须先读全文，不能只读摘要。
3. T1 SDK/实测资料只作对标；T1 的动作 ID、优先级、频率不等于 Collie 事实。

权威顺序：

`proto/schema/HAL 合同` → `已确认产品接口` → `IF-TS/IF-SEC 语义` → `T1 证据` → `设计建议`。

---

## 2. 必须建立的系统边界

```text
大脑 Agent/LLM
  │  task/request（token/source_type/task_type/params）
  ▼
task_engine（任务受理/仲裁/生命周期）
  │  executor/ctl（start/pause/resume/cancel）        ┌──────────────┐
  ├──────────────────────────────► 小脑·导航 nav2      │ NaviState    │
  ├──────────────────────────────► 小脑·跟随 follow    │ FollowState  │
  │                                                     └──────────────┘
  │  set_action/get_action（仅动作型任务）
  ▼
MC（mc_gateway / Worker / RT / Safety）
  ▲
  │  set_input_source + locomotion/velocity（连续技能）
  │
导航/跟随/RC/VR/其他速度源
```

**硬规则：**

1. 大脑**不直接**调用 MC；大脑只经 `task_engine` 的 `task/request`。
2. 动作型任务（姿态/舞蹈/表演/全身动作）走 `set_action`，**不走** `set_input_source`。
3. 连续技能（跟随/导航/遥控/VR）走 `set_input_source + locomotion/velocity`，**不走** `set_action`。
4. `task_engine` 负责任务仲裁；`state_machine` 负责 SystemState/E_STOP；`platform Safety` 负责安全事实/急停入口；MC 不发布第二份全局 E_STOP。
5. `follow`/`navi` 是**小脑技能执行器**，不是 MC 内部 Runner；它们只通过 MC 的输入源/速度接口驱动。
6. `RC` = Remote Controller，授权遥控器/手柄；它是高优先级速度源，不是 Task，也不直接写 HAL。

### 2.1 参考文档的定位：内部算法 API，不是系统接口

`跟随&导航系统接口文档_v1.0.md` 是“跟随/导航算法包”的 Python 级合同，包含：

- 数据类型：`ReID`、`ColorImage`、`DepthImage`、`TargetMask`、`MapPoint`、`RobotPose`、`PointCloud`、`GridMap`、`Twist`；
- 算法：`lock_target_feature`、`match_target_feature`、`locate_target`、`plan_global_path`、`build_occmap`、`plan_local_path`、`follow_local_path`；
- 执行：`execute_speed_cmd`。

它缺少系统接口必须有的：`source`、`priority`、`lease`、`seq`、`stamp`、`frame`、`task_id`、`state`、`E-stop`、`task_engine`、`McCommonState`。因此**不能把它当作 MC 的外部接口**。

必须做一张冲突/映射表：

| 文档写法 | 问题 | 设计处理 |
|---|---|---|
| `execute_speed_cmd(cmd)` 直接驱动底盘 | 与实际“MC 唯一 writer + 输入源仲裁”冲突；它自己写“不仲裁来源、一律执行” | **外部不用此函数**；内部算法止于 `follow_local_path` 产出 `Twist`，再由 `VelocityPublisherAdapter` 发 `locomotion/velocity`；执行仍走 MC 的 `set_input_source + velocity` |
| `watchdog_timeout: 10` 秒 | 与产品源租期 1000ms、HAL 15ms watchdog 冲突 | 不复制这个值；外部源租期 1000ms、HAL watchdog 15ms，内部算法自己的 10s 只能作为算法层兜底，不能替代 MC 保护 |
| `Twist`（linear_x/y/z, angular_x/y/z） | 是算法内部/geometry_msgs 风格；缺 `source/seq/stamp/frame/TTL/level` | 作为内部算法类型；对外映射到 `LocomotionVelocity`：`linear_x→forward_velocity`、`linear_y→lateral_velocity`、`angular_z→angular_velocity`，其余分量不得作为外部字段 |
| `kinematics: mecanum` | Collie 是轮足机器人，不应在接口里写死 | 由 `RobotDescription`/底盘配置决定；接口只传规范速度与来源 |
| 没有 task/brain/state/E-stop | 只覆盖算法链，不覆盖系统边界 | 外部接口文档必须补 `TaskState/FollowState/NaviState/McCommonState/SystemState` 与 E-stop 权威 |

**结论**：这份文档保留为“小脑跟随/导航算法内部 API 附录”，外部系统接口另建。不要把两者合成一份。

---

## 3. 接口分层（必须在 Stage 1 明确）

### 3.1 三层接口

| 层 | 生产者 → 消费者 | 例子 |
|---|---|---|
| L1 任务层 | 大脑/入口 → task_engine | `task/request`、`task/cancel`、`task/state` |
| L2 技能层 | task_engine → 小脑技能执行器 | `executor/ctl`、`follow/task_ctrl`、`navi/set_task` |
| L3 运动层 | 小脑技能执行器/RC → MC | `set_input_source`、`locomotion/velocity`、`set_action` |
| L4 状态/安全层 | MC/Safety/StateMachine → 全系统 | `mc/common/state`、`follow/state`、`navi/state`、`system/state`、`safety/status` |

### 3.2 两个 MC 指令面（不能混）

| 类型 | 入口 | 适用 | 是否占输入源租期 | 完成判定 |
|---|---|---|---|---|
| 离散动作 | `set_action` / `get_action` | 站立、姿态、舞蹈、表演、全身动作 | 否 | `get_action` / `McCommonState.action_info` |
| 连续速度 | `set_input_source` + `locomotion/velocity` | 跟随、导航、遥控、VR、运镜 | 是（1000ms 看门狗） | 来源状态 + MC 状态 + 任务状态 |

### 3.3 状态所有权

| 状态 | 唯一 owner | 消费者 | 不能做什么 |
|---|---|---|---|
| `TaskState` / `task_stage` | task_engine | 大脑/APP/云 | 不代替 Follow/Navi 域状态 |
| `FollowState`（0–7） | follow 执行器 | task_engine/状态聚合 | 不冒充 TaskState |
| `NaviState`（0–8） | nav2/导航执行器 | task_engine/状态聚合 | 不冒充 TaskState |
| `McCommonState` | MC | task_engine/大脑/APP | 不发布第二份 TaskState |
| `SystemState/E_STOP` | state_machine | 全系统 | MC/安全模块不得发布第二份 |
| `SafetyStatus` | platform Safety | MC/task_engine | 不是 E_STOP 状态本身 |
| `ActionEpoch` | MC RT | 内部 | 不暴露为产品任务 ID |

---

## 4. Stage 1：只交 `00_INTERFACE_SCOPE_AND_MATRIX.md`

**这一阶段不要写 proto/msg 字段，不要写实现。** 只把边界和矩阵定住。

必须包含：

1. **输入读取记录**：实际打开了哪些文件/章节；`跟随&导航...` 是否为 0 字节、是否已读；打不开的链接要列出来。
2. **源文档分类表**：每个输入是“外部系统接口/内部算法 API/证据/背景”；把 `execute_speed_cmd`、`Twist`、`GridMap`、`follow_local_path` 标成内部算法，不得混入外部接口矩阵。
2. **角色与边界图**：大脑、task_engine、state_machine、platform Safety、nav、follow、MC、HAL；标明“不直连”。
3. **接口分层表**：L1/L2/L3/L4。
4. **两个 MC 指令面**：动作型 vs 连续型；为什么不能混。
5. **接口矩阵**（至少 14 行）：

| ID | 接口 | 生产者 | 消费者 | 类型 | 方向 | 频率/时限 | 主要状态 | 失败 | 权威源 |
|---|---|---|---|---|---|---|---|---|---|

建议覆盖：

- `task/request`、`task/cancel`、`task/state`
- `executor/ctl`（start/pause/resume/cancel）
- `follow/task_ctrl`、`follow/set_follow_task_biped`
- `navi/set_task`、`navi/load_map`
- `set_action` / `get_action`
- `set_input_source` / `get_current_input_source`
- `locomotion/velocity`
- `mc/common/state`
- `follow/state`、`navi/state`
- `system/state`、`safety/status`、`trigger_estop`/`release_estop`
- `perception/follow_candidates`（仅作为 follow 输入，不属于 MC 合同）

6. **状态所有权表**（§3.3 扩展）。
7. **时序总览**：至少 4 条：
   - 大脑请求跟随：TaskRequest→仲裁→ExecutorCtl→Follow→SetInputSource→Velocity→MC→FollowState→TaskState；
   - 导航：TaskRequest→Navi→SetInputSource→Velocity→MC→NaviState；
   - 动作型：TaskRequest→SetMcAction→GetMcAction/McCommonState；
   - 抢占/取消/急停各一条。
8. **5–8 个待拍板问题**：
   - `follow/task_ctrl` 与 `set_follow_task_biped` 是否合并/保留两层？
   - `NaviState` 2s 周期是否足够？到达/失败是否要事件加速？
   - `set_input_source` 优先级/超时用 T1 的 0–100/1000ms，还是 Collie 另定？
   - `TaskState` 与 `FollowState/NaviState` 的映射表由谁维护？
   - `task_id` 与 `token` 的边界是否沿用？
   - `RC` 抢占 follow/nav 时，技能执行器应收到 cancel 还是 pause？
   - `follow` 目标丢失 3s 防抖是否作为 Collie 默认？
   - `navi` 低功耗/暂停与 MC 的 SAFE_HOLD/DAMPING 如何解耦？

9. **非目标**：不设计 follow/nav 算法、不设计 MC Runner、不设计 UI、不设计云端、不改 P0。

### Stage 1 通过标准

- 每个接口都有唯一生产者/消费者/owner；
- 大脑→MC 没有直连箭头；
- 两个指令面没有混；
- 状态没有双 owner；
- 失败/取消/抢占都有责任方；
- 至少 5 个待拍板问题，不能假装都定了。

---

## 5. Stage 2：消息/服务目录 + 状态机

Stage 1 通过后，交：

- `01_MESSAGE_CATALOG.md`
- `02_STATE_MACHINES.md`
- `APPENDIX_A_INTERNAL_API.md`（内部算法 API 附录，不是外部合同）

要求：

1. 每个接口：字段名、类型、单位、枚举、必填/可选、默认值、时效、QoS/频率、错误码、版本。
2. 每个字段标注证据：`【T1 SDK原文】/【T1实测】/【产品拟定】/【本设计】/【待定】`。
3. 状态机：
   - TaskState（CREATED/PENDING/RUNNING/PAUSED/COMPLETED/FAILED/ABORTED/CANCELED）；
   - FollowState（0–7）；
   - NaviState（0–8）；
   - McCommonState 的 action_info/input_source/fsm/form/posture；
   - 取消/抢占/超时/目标丢失/E-stop 的迁移。
4. 4 条 sequenceDiagram：follow、nav、action、RC takeover/cancel/E-stop。
5. `follow`/`nav` 只通过 `set_input_source + velocity` 驱动 MC；动作型只通过 `set_action`；不得新增第三通道。
6. 不设计 MC 内部 Runner/算法；只引用 V1.3 的 `I10/I12/I13/I18/I22` 作为边界。
7. **先真读 N 原文**（23,649 bytes / 501 行）：更新输入记录，逐项核对 `Twist`、`execute_speed_cmd`、`watchdog_timeout: 10`、`kinematics: mecanum`、`follow_local_path`；不得再写“未取得全文”。
8. **附录 A 必须单独存在**，包含：
   - A.1 定位：内部算法 API，不是 MC 外部合同；
   - A.2 数据类型：ReID/ReIDLibrary/ColorImage/DepthImage/TargetMask/MapPoint/RobotPose/PointCloud/GridMap/Twist；
   - A.3 算法：lock/match/update/locate/plan_global_path/build_occmap/plan_local_path/follow_local_path；
   - A.4 执行适配：`follow_local_path → Twist → VelocityPublisherAdapter → locomotion/velocity`；`execute_speed_cmd` 只作仿真/台架内部函数；
   - A.5 映射与冲突：`Twist→LocomotionVelocity`、10s≠MC 租期、mecanum 参数化、缺 source/seq/stamp/frame/TTL；
   - A.6 非目标。
9. **补 IF-TS-14 物理绑定表**：`executor/ctl` 逻辑契约 ↔ `follow/task_ctrl`、`follow/set_follow_task_biped`、`navi/set_task`、`navi/load_map`；明确哪个是主入口、哪个是兼容/域内映射。

---

## 6. Stage 3：失败、时序、安全、测试

交：

- `03_FAILURE_TIMING_SECURITY.md`
- `04_TEST_MATRIX.md`

必须覆盖：

| 场景 | 期望 |
|---|---|
| 目标丢失 | FollowState=3/5/6；follow 减速/停；task_engine 决定 pause/cancel；不得由 MC 猜零速 |
| odom 不可信 | task_engine 拒绝/取消；follow/nav 不能继续用漂移速度 |
| RC 抢占 | 高优先级 source 获得输入源；follow/nav 收到 pause/cancel 并释放；MC 不双源 |
| 输入源超时 | 1000ms 静默释放；velocity TTL 先失效；MC 制动/保护 |
| 任务取消 | ExecutorCtl cancel → 技能停 → DELETE source → MC 停；TaskState 终态 |
| 目标到达 | NaviState=4/FollowState 到位；技能停；source DELETE；不要保持旧速度 |
| E-stop | state_machine E_STOP；MC 本地保护；所有技能 cancel；硬件链独立 |
| 重复/乱序/伪造 | token/task_id/source/seq/时间戳校验；拒绝并留痕 |
| 低电/过热 | task_engine 门控/取消；不是 MC 自己决定任务 |

时序表：

- 任务事件级；
- follow/nav velocity ≥10Hz；
- source timeout 1000ms；
- navi/state 2s；
- mc/common/state 50Hz；
- MC 50/200/1000Hz；
- Safety 100Hz/30ms；
- E-stop 硬件独立。

测试矩阵：

- 接口合同/Schema；
- 状态机全迁移；
- 抢占矩阵；
- 取消限时；
- 目标丢失/odom 失效/低电；
- 重复/乱序/伪造；
- HIL/实机签收边界。

---

## 7. Stage 4：集成与评审

交：

- `05_INTEGRATION_REVIEW.md`
- `06_OPEN_QUESTIONS.md`（可合并）

必须：

1. 映射到现有 `IF-TS-01/03/11/14/15`、`IF-SEC-01/02/03/06`；
2. 映射到 V2 MC 书的 E01–E14/I01–I30（只引用，不复制）；
3. 检查 `TaskState/FollowState/NaviState/McCommonState/SystemState` 无第二 owner；
4. 检查 brain→MC 无直连；
5. 检查动作/速度两指令面没有混；
6. 列出“接口已定义但无真实对端/无 HIL/无签发”的清单；
7. 给出“可编码/可联调/可上机”的分级结论；不能上机要明确说。

---

## 8. 写作规则

- 中文、短句、表优先；
- 每个接口必须有 producer/consumer/owner/频率/失败；
- 每个状态必须有唯一 owner；
- 每个错误必须有“谁检测、谁反应、谁记录”；
- 不把 T1 的数值当 Collie 事实；
- 不新增第三指令面；
- 不把 `follow`/`nav` 写成 MC 内部 Runner；
- 不把 `RC` 写成 Task；
- 不把 `set_action` 与 `set_input_source` 混用；
- 不用“应该/可能”代替决定；未定的放 Open Questions。

---

## 9. 最短启动语（可直接发 GPT）

```text
你是 Collie 运控系统接口设计负责人。请为“Collie MC ↔ 大脑 / 小脑导航 / 跟随”设计一份可分阶段交付的接口文档。不要重传/新建仓库，直接用现有 GitHub 仓库：
https://github.com/bgzou/motion-runner-arch-review-20261122

先读：
- architecture/architecture-design.md（§3.6.4/§3.6.5、§3.8.1）
- architecture/task-engine-and-state-machine.md（§5.7，IF-TS-01/03/11/14/15）
- architecture/security-module-architecture.md（§12.7，IF-SEC-01/02/03/06）
- v1.3/merged/Collie_MC_V1.3_Full_D0-D16_50Hz.md
- v1.3/REVIEW_V1.3.md、v1.3/ADR-25_策略频率50Hz.md

硬规则：
1) 大脑不直连 MC，只经 task_engine 的 task/request；
2) 动作型任务走 set_action/get_action；连续技能走 set_input_source + locomotion/velocity；不得混；
3) follow/nav 是小脑技能执行器，不是 MC 内部 Runner；
4) TaskState、FollowState、NaviState、McCommonState、SystemState 各有唯一 owner；
5) MC 只通过 mc/common/state 向上回报；全局 E_STOP 只在 state_machine；
6) RC 是授权遥控器/手柄，不是 Task；
7) 不新增第三指令面；未定的放 Open Questions。
8) N 原文（interface-design/input/follow_nav_interface_v1.0.md）是内部算法 API，不是系统接口：`execute_speed_cmd` 直接驱动底盘/10s 看门狗/`Twist` 不能当 MC 外部合同；内部算法止于 `follow_local_path`，外部仍用 `set_input_source + locomotion/velocity`；必须做“文档写法/问题/设计处理”冲突表。

Stage 1 只交 00_INTERFACE_SCOPE_AND_MATRIX.md：
- 输入读取记录（打不开的链接要列出；本地跟随/导航文档若为空要说明）；
- 角色/边界图；
- L1–L4 接口分层；
- 两个 MC 指令面；
- 至少 14 行接口矩阵（ID/接口/生产者/消费者/类型/方向/频率/状态/失败/权威源）；
- 状态所有权表；
- 4 条时序总览（follow/nav/action/抢占取消急停）；
- 5–8 个待拍板问题；
- 非目标。
不要写 proto/msg 字段，不要写实现。等我确认后再做 Stage 2 消息目录/状态机。
```

---

## 10. 备注

- 你本机的 `跟随&导航系统接口文档_v1.0.md` 是 0 字节；如果它本应有内容，请先替换成有效文件，或把正文贴给 GPT。
- 现有仓库已足够支撑 Stage 1；不需要把 V1.3 再上传一遍。
- 如果 GPT 打不开 `architecture/` 链接，让它先读仓库根 README 的索引，或把对应 `.md` 原文粘贴给它。
