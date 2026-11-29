# 审阅意见：Stage 1 v3 + 附录 A

**对象**：`00_INTERFACE_SCOPE_AND_MATRIX_v3.md`（41,009 bytes / 446 行）  
**附录**：`APPENDIX_A_INTERNAL_API.md`（26,171 bytes / 259 行）  
**基线**：v2 90/100；N 原文 23,649 bytes / 501 行  
**结论**：**文档质量 94/100；但作为“MC 接口主文档”，范围过宽，MC 适配度约 82/100。两个硬门槛已关闭。**

---

## 1. 两个硬门槛已关闭

### 1.1 N 原文确实读了

v3 §1 已改为：

> N 已读取全文 23,649 bytes / 501 行；§1 类型、§2–9 算法、§10 执行；五项逐行核验见 §8.1。

并且 §8.1 给出 N 原文行号、`Twist`、`follow_local_path`、`execute_speed_cmd`、`watchdog_timeout: 10`、`mecanum` 的逐项核对。这个门槛通过。

### 1.2 附录 A 已交付

`APPENDIX_A_INTERNAL_API.md` 有完整 A.1–A.6：

- 内部类型表（ReID/ColorImage/GridMap/Twist 等）；
- 跟随/导航算法接口；
- `follow_local_path` 首拍/空轨迹/断流；
- `Twist → LocomotionVelocity` 映射；
- 外部合同必须具备而 Twist 不具备的语义；
- N 原文冲突及处置总表；
- 非目标与待确认边界。

这个附录可以作为“内部算法 API 参考”保留，**不是 MC 外部合同**，定位正确。

---

## 2. 作为“系统级接口文档”的优点

1. HAL 边界进入图：`MC → HAL`、`HAL → MC`，业务模块不直达关节。
2. 29 行矩阵，I02/I23 取消入口复核清楚：I02 唯一正式任务控制，I23 仅兼容候选。
3. I14 订阅方复核：不再默认 follow/nav 直订 `mc/common/state`；主合同保留 task_engine/安全，HMI/follow/nav 待签。
4. 5.1 IF-TS-14 绑定表给出方案 A/B，并明确“两个端点不能同时当主入口”。
5. 8.3 失败责任边界完整。
6. 附录 A 对 `execute_speed_cmd`、10s、mecanum 的处理正确。

---

## 3. 对“MC 接口负责人”来说的范围问题

你主要负责运控接口，不负责大脑/小脑内部领域。v3 里有些内容**不应该由 MC 单方面写死**：

| v3 内容 | 谁的领域 | 对 MC 接口的影响 | 建议 |
|---|---|---|---|
| TaskState 生命周期、任务仲裁、取消 | task_engine/平台 | MC 只需知道 `task_id/token` 与取消事实 | 写成“对端义务/待确认”，不要作为 MC 合同 |
| FollowState 0–7、NaviState 0–8 | follow/nav 领域 | MC 只需要域状态用于关联/观测，不拥有 | 写成“peer state，MC 不定义枚举” |
| IF-TS-14 物理主入口选 executor/ctl 还是 follow/task_ctrl | 平台 + follow/nav | MC 只接收动作或速度，不决定技能生命周期入口 | 放“对端待谈”，MC 不拍板 |
| I02 task/control 唯一取消入口 | task_engine/平台 | MC 不拥有任务取消 | 写成“平台建议”，不是 MC 合同 |
| `follow/task_ctrl`、`navi/set_task` 的启动/暂停语义 | follow/nav | MC 只消费 `set_input_source` + velocity | 放附录/对端待谈 |
| HMI/follow/nav 是否直订 `mc/common/state` | 平台/安全/技能 | 影响 MC 上行订阅授权与频次 | 放 OP，由 MC 提出订阅能力，对端确认 |
| `Twist`/`follow_local_path` 算法细节 | 小脑算法 | MC 只消费适配后的 velocity | 附录 A 保留，不进入 MC 合同 |

**结论**：v3 作为“系统接口上下文”很好，但 MC 主文档应改成：

> **MC 自有接口合同 + 对端必须提供的输入/承诺 + 未定项清单**

而不是把 Task/Follow/Navi 的内部语义一起冻结。

---

## 4. 建议的 MC 接口分层

### MC 自有（可以单方面定义/提议）

- `set_action` / `get_action`：动作型任务入口、受理≠完成、取消/状态查询边界；
- `set_input_source` / `get_current_input_source`：速度源登记、优先级、超时、释放、查询不授权；
- `locomotion/velocity`：速度字段、`source/seq/stamp/frame/ttl/level`、有效性、拒收；
- `mc/common/state`：MC 唯一主动上行状态、频率、时效、陈旧标记；
- `SafetyLease`/`ControlLease` 内部边界（不暴露为产品接口）；
- 唯一 writer、输入源仲裁、过期/乱序/NaN/越界保护；
- 动作/速度两指令面不得混用；
- 拒绝/降级/停车的 MC 行为。

### 对端必须确认（不能 MC 单方面写死）

- `task_engine`：`task_id/token`、取消语义、TaskState 映射、哪个任务允许走动作面/速度面；
- `follow/nav`：source 名/优先级、域状态、速度频率、目标丢失/到达/失败时如何停；
- `brain`：只通过 task_engine，不直连 MC；任务参数/确认；
- `state_machine`/`Safety`：SystemState/E_STOP 的权威、门控事实、急停链路；
- `RC`：source 名/优先级、是否允许特定姿态动作；
- `HMI`：是否订阅 `mc/common/state`，权限/频次。

### 只作参考（不进入 MC 合同）

- 附录 A 的 ReID/GridMap/Twist/planner/follower；
- `execute_speed_cmd`（仅仿真/台架）；
- `follow_local_path` 内部细节；
- 10s 算法看门狗、mecanum 参数。

---

## 5. 评分

| 维度 | 满分 | 得分 | 说明 |
|---|---:|---:|---|
| N 原文核验 | 15 | 15 | 501 行、五项核对 |
| 内部 API 附录 | 15 | 15 | A.1–A.6 完整 |
| 系统边界 | 15 | 14 | HAL/平台/小脑/MC 清楚 |
| 矩阵/状态 | 15 | 14 | 29 行，I02/I23/I14 复核 |
| 时序/失败 | 10 | 9 | 四条链 + 8.3 |
| 冲突处理 | 10 | 10 | execute/10s/Twist/mecanum 到位 |
| MC 接口适配度 | 15 | 9 | 范围过宽，替对端做了决定 |
| 可进入 Stage 2 | 5 | 3 | 需先重划 MC 自有/对端待谈 |
| **合计** | **100** | **89** | 文档质量 94；MC 适配 82 |

> 打分说明：94 是“系统接口文档质量”；89 是“以你 MC 接口负责人视角”的综合分。两者不矛盾。

---

## 6. 下一步

不要直接让 GPT 写 `01_MESSAGE_CATALOG`。先让它交一份：

**`00_MC_INTERFACE_BOUNDARY.md`**

内容：

1. MC 自有接口清单（动作/速度/状态/安全输入）；
2. 对端义务清单（task_engine/follow/nav/brain/RC/safety/HMI）；
3. 未定项清单（必须与对端谈，不得写死）；
4. MC 不负责的领域（TaskState/FollowState/NaviState/算法/任务仲裁）；
5. 与 v3 的差异：只保留 MC 需要部分，其他降为“参考/待谈”。

然后才是：

- `01_MC_MESSAGE_CATALOG.md`
- `02_MC_STATE_AND_FAILURE.md`
- `APPENDIX_A_INTERNAL_API.md`（保留参考）

**不能上机**：P0、50Hz WCET、HAL watchdog、双足/Q2B 资产仍未闭环；本审阅只评接口文档，不是功能安全或 HIL。
