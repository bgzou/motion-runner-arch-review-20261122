# 给 GPT 的 MC 接口任务书（运控接口负责人版）

> **角色**：你是 Collie 运控（MC）接口负责人，不是大脑/小脑领域设计负责人。  
> **目标**：定义 MC 自有接口合同 + 对端必须提供的输入/承诺 + 未定项。  
> **不要**替 task_engine/follow/nav/brain 决定内部状态机、算法、任务仲裁。  
> **复用仓库**：`https://github.com/bgzou/motion-runner-arch-review-20261122`；不新建仓库。

---

## 0. 一句话

**MC 负责“怎么安全地执行一个动作或一个速度”；不负责“任务怎么仲裁、跟随怎么规划、导航怎么决策”。**

---

## 1. 在线输入

1. Stage 1 v3（系统上下文）：
   `https://raw.githubusercontent.com/bgzou/motion-runner-arch-review-20261122/main/interface-design/00_INTERFACE_SCOPE_AND_MATRIX_v3.md`
2. Stage 1 v3 审阅：
   `https://raw.githubusercontent.com/bgzou/motion-runner-arch-review-20261122/main/interface-design/REVIEW_INTERFACE_STAGE1_V3.md`
3. 内部算法 API 附录：
   `https://raw.githubusercontent.com/bgzou/motion-runner-arch-review-20261122/main/interface-design/APPENDIX_A_INTERNAL_API.md`
4. N 原文：
   `https://raw.githubusercontent.com/bgzou/motion-runner-arch-review-20261122/main/interface-design/input/follow_nav_interface_v1.0.md`
5. MC 所有权矩阵：
   `https://raw.githubusercontent.com/bgzou/motion-runner-arch-review-20261122/main/interface-design/MC_INTERFACE_OWNERSHIP_MATRIX.md`
6. 现有仓库：
   - `architecture/architecture-design.md`
   - `architecture/task-engine-and-state-machine.md`
   - `architecture/security-module-architecture.md`
   - `v1.3/merged/Collie_MC_V1.3_Full_D0-D16_50Hz.md`
   - `v1.3/REVIEW_V1.3.md`
   - `v1.3/ADR-25_策略频率50Hz.md`

---

## 2. MC 自有 vs 对端

### MC 自有（可以定义/提议）

- `set_action` / `get_action`：动作型入口、受理≠完成、取消/状态查询边界；
- `set_input_source` / `get_current_input_source`：速度源登记、优先级、超时、释放、查询不授权；
- `locomotion/velocity`：字段、`source/seq/stamp/frame/ttl/level`、有效性、拒收、失效保护；
- `mc/common/state`：唯一主动上行、字段、50Hz、时效、陈旧标记；
- `ControlLease` / `SafetyLease` 内部边界；
- 唯一 HAL writer、输入源仲裁、过期/乱序/NaN/越界保护；
- 动作/速度两指令面不得混用。

### 对端必须确认（不能 MC 单方面写死）

- `task_engine`：`task_id/token`、取消、TaskState 映射、动作/速度分流；
- `follow/nav`：source 名/优先级、速度频率、坐标系、目标丢失/到达/失败时如何停；
- `brain`：只通过 `task/request`，不直连 MC；
- `state_machine`/`Safety`：SystemState/E_STOP 权威、门控事实、急停链；
- `RC`：source 名/优先级、是否允许特定姿态；
- `HMI`：是否订阅 `mc/common/state`、权限/频次。

### MC 不负责（只引用/降为参考）

- TaskState 生命周期、任务仲裁、取消语义；
- FollowState/NaviState 枚举与迁移；
- IF-TS-14 物理主入口选择；
- follow/nav 的 ReID/GridMap/规划/跟随算法；
- `execute_speed_cmd`（仅仿真/台架）；
- 平台 E_STOP 状态机。

---

## 3. Stage 1：只交 `00_MC_INTERFACE_BOUNDARY.md`

不要写 proto/msg 字段。必须包含：

1. **输入读取记录**：实际打开的链接、N 原文行数、失败链接要列出。
2. **MC 自有接口清单**：每个接口的 producer/consumer、MC 保证、失败、时效。
3. **对端义务清单**：task_engine/follow/nav/brain/RC/safety/HMI；每条标 `MC 需要对方提供` / `对方需要 MC 提供`。
4. **所有权矩阵**：`MC-owned / peer-owned / platform-owned / reference-only` 四类。
5. **不写死清单**：TaskState/FollowState/NaviState/IF-TS-14 主入口/取消入口等，明确“待对端确认”，不得替对端拍板。
6. **MC 边界图**：只画 MC 周边；大脑/小脑内部用灰盒。
7. **5–8 个必须和对端谈的问题**。
8. **非目标**：不设计大脑/小脑内部、不设计算法、不设计 HAL 实现。

### Stage 1 通过标准

- 每个接口都有唯一 owner；
- MC 只承诺自己能做到的；
- 对端未定的，写“待谈”，不写死；
- 动作/速度两面不混；
- 不把 TaskState/FollowState/NaviState 当 MC 合同；
- 不把 `execute_speed_cmd` 当外部入口。

---

## 4. Stage 2：MC 自有接口合同

Stage 1 通过后交：

- `01_MC_MESSAGE_CATALOG.md`
- `02_MC_STATE_AND_FAILURE.md`
- `APPENDIX_A_INTERNAL_API.md`（引用/保留，不重写）

要求：

1. 每个 MC 字段：类型、单位、枚举、必填/可选、默认、时效、QoS/频率、错误码、版本。
2. `locomotion/velocity` 必须包含：`source`、`seq`、`stamp`、`frame`、`ttl`、`level`、`vx/vy/wz`；其余分量禁用。
3. `set_input_source`：source/priority/timeout/lease/delete/preempt/查询不授权。
4. `set_action/get_action`：action_id、task_id/token（如对端提供）、受理/执行/完成/取消/失败；受理≠完成。
5. `mc/common/state`：50Hz、动作/输入源/形态/运动/安全/故障/时效；陈旧标 UNKNOWN。
6. `02_MC_STATE_AND_FAILURE.md`：只写 MC 内部执行态/输入源态/保护态，不写 TaskState/FollowState/NaviState 迁移；对端状态只作为 opaque 输入/输出引用。
7. 失败矩阵：源超时、seq 倒退、frame 不符、NaN/越界、双源、HAL 拒收、SafetyLease 失效、P0 切换风险。
8. 测试矩阵：合同/Schema、状态、抢占、超时、乱序/伪造、HIL 边界。

---

## 5. Stage 3：联调与对端确认

交：

- `03_MC_INTERFACE_TEST_MATRIX.md`
- `04_PEER_NEGOTIATION_CHECKLIST.md`

必须：

1. 每个 MC 接口有对端确认项（谁提供、谁消费、谁签字）；
2. 对端未确认的字段/时限标 `TBD`，不能假装已定；
3. TaskState/FollowState/NaviState 只作为引用，不作为 MC 合同；
4. 给出“可编码/可联调/可上机”分级；不能上机要明说；
5. P0、50Hz WCET、HAL watchdog、双足/Q2B 资产仍作为上机门槛。

---

## 6. 写作规则

- 中文、短句、表优先；
- 每个接口有 owner/频率/失败；
- 每个未定项有 owner 和截止阶段；
- 不替对端决定任务/跟随/导航内部；
- 不把内部算法 API 升格为外部合同；
- 不新增第三指令面；
- 不用“应该/可能”代替决定；未定就写 TBD；
- T1 数值只作对标，不是 Collie 验收值。

---

## 7. 最短启动语（直接发 GPT）

```text
你是 Collie 运控（MC）接口负责人，不是大脑/小脑领域设计负责人。只定义 MC 自有接口合同、对端义务和未定项，不替 task_engine/follow/nav 决定内部状态机、算法或任务仲裁。

先读：
https://raw.githubusercontent.com/bgzou/motion-runner-arch-review-20261122/main/interface-design/00_INTERFACE_SCOPE_AND_MATRIX_v3.md
https://raw.githubusercontent.com/bgzou/motion-runner-arch-review-20261122/main/interface-design/REVIEW_INTERFACE_STAGE1_V3.md
https://raw.githubusercontent.com/bgzou/motion-runner-arch-review-20261122/main/interface-design/APPENDIX_A_INTERNAL_API.md
https://raw.githubusercontent.com/bgzou/motion-runner-arch-review-20261122/main/interface-design/input/follow_nav_interface_v1.0.md
https://raw.githubusercontent.com/bgzou/motion-runner-arch-review-20261122/main/interface-design/MC_INTERFACE_OWNERSHIP_MATRIX.md

Stage 1 只交 00_MC_INTERFACE_BOUNDARY.md：
- MC 自有接口清单；
- 对端义务清单；
- MC-owned / peer-owned / platform-owned / reference-only 矩阵；
- 不写死清单（TaskState/FollowState/NaviState/IF-TS-14 主入口/取消入口等）；
- MC 边界图（对端用灰盒）；
- 5–8 个对端问题；
- 非目标。
不要写 proto/msg 字段，不要替对端决定内部语义。等我确认后再做 Stage 2。
```
