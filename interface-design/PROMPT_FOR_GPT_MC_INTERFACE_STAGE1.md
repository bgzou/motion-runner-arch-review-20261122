# 给 GPT 的下一步任务书：MC 接口边界 Stage 1

> **角色**：Collie 运控（MC）接口负责人。  
> **任务**：只写 `00_MC_INTERFACE_BOUNDARY.md`，不写字段、不写实现、不替大脑/小脑/平台决定内部语义。  
> **前置**：Stage 1 v3、附录 A、MC 所有权矩阵已评审；v3 是系统上下文，不是 MC 合同。

---

## 0. 一句话

**先划清“MC 自己能定什么、必须和对端谈什么、完全不归 MC 什么”，再谈字段。**

---

## 1. 先读

- v3：`interface-design/00_INTERFACE_SCOPE_AND_MATRIX_v3.md`
- 附录 A：`interface-design/APPENDIX_A_INTERNAL_API.md`
- MC 所有权矩阵：`interface-design/MC_INTERFACE_OWNERSHIP_MATRIX.md`
- v3 审阅：`interface-design/REVIEW_INTERFACE_STAGE1_V3.md`
- N 原文：`interface-design/input/follow_nav_interface_v1.0.md`

在线：
- https://raw.githubusercontent.com/bgzou/motion-runner-arch-review-20261122/main/interface-design/00_INTERFACE_SCOPE_AND_MATRIX_v3.md
- https://raw.githubusercontent.com/bgzou/motion-runner-arch-review-20261122/main/interface-design/APPENDIX_A_INTERNAL_API.md
- https://raw.githubusercontent.com/bgzou/motion-runner-arch-review-20261122/main/interface-design/MC_INTERFACE_OWNERSHIP_MATRIX.md
- https://raw.githubusercontent.com/bgzou/motion-runner-arch-review-20261122/main/interface-design/REVIEW_INTERFACE_STAGE1_V3.md
- https://raw.githubusercontent.com/bgzou/motion-runner-arch-review-20261122/main/interface-design/input/follow_nav_interface_v1.0.md

---

## 2. 只写这些内容

`00_MC_INTERFACE_BOUNDARY.md`：

1. **MC 自有接口清单**
   - `set_action/get_action`
   - `set_input_source/get_current_input_source`
   - `locomotion/velocity`
   - `mc/common/state`
   - 输入源仲裁/ControlLease/SafetyLease/唯一 HAL writer（内部，不暴露）
   - 每条：用途、MC 保证、失败、频率/时效、谁是生产者/消费者。

2. **对端义务清单**
   - task_engine：task_id/token、取消、TaskState 映射、动作/速度分流；
   - follow/nav：source 名/优先级、速度频率、坐标/参考点、目标丢失/到达/失败时如何停；
   - brain：只经 task_engine，不直连 MC；
   - state_machine/Safety：SystemState/E_STOP 权威、门控事实、急停链；
   - RC：source 名/优先级、是否允许特定姿态；
   - HMI：是否订阅 `mc/common/state`、权限/频次。
   - 每条标：`MC 需要对方提供` / `对方需要 MC 提供` / `待签`。

3. **四类所有权矩阵**
   - `MC-owned`：MC 可定义/提议；
   - `peer-owned`：follow/nav/大脑/RC 内部；
   - `platform-owned`：task_engine/state_machine/Safety；
   - `reference-only`：N 的内部算法 API/附录 A。
   - 每个接口只能落一类；不能既 MC-owned 又 peer-owned。

4. **不写死清单**
   - TaskState/FollowState/NaviState 枚举和迁移；
   - 任务仲裁/取消语义；
   - IF-TS-14 物理主入口（executor/ctl vs follow/task_ctrl/navi/set_task）；
   - I02 与 I23 的兼容/取消入口；
   - 速度坐标系/参考点/形态方向；
   - ControlLease 1000ms vs 500/150ms；
   - follow/nav 是否直订 `mc/common/state`。
   - 每项：为什么不能由 MC 单方面定、找谁谈、最晚哪个阶段定。

5. **MC 边界图**
   - 只画 MC 周边；大脑/小脑/平台用灰盒；
   - 明确两个指令面：动作 vs 连续速度；
   - 明确唯一 HAL 出口；
   - 不画 TaskState/FollowState/NaviState 内部状态机。

6. **5–8 个对端问题**
   - 给 task_engine、follow/nav、brain、Safety、RC、HMI 各至少 1 个。

7. **非目标**
   - 不写 proto/msg/srv 字段、枚举、QoS、错误码；
   - 不写 MC 内部 Runner/HAL/算法实现；
   - 不替对端决定内部语义；
   - 不把附录 A 升格为外部合同；
   - 不宣称 P0/50Hz/HIL 已关闭。

---

## 3. 硬规则

1. MC 只负责“怎么安全地执行一个动作或一个速度”。
2. 动作型走 `set_action/get_action`；连续型走 `set_input_source + locomotion/velocity`；不得混。
3. `TaskState/FollowState/NaviState` 是对端状态，不是 MC 合同；MC 只引用/映射。
4. `mc/common/state` 是 MC 唯一主动上行；follow/nav/HMI 直订待签。
5. 全局 E_STOP 只在 state_machine；MC 只做本地保护。
6. `execute_speed_cmd` 只仿真/台架；产品走 `follow_local_path → Twist → VelocityPublisherAdapter → velocity`。
7. 未定项写 `TBD` + owner + 截止阶段，不写“应该/可能”。
8. 不新增第三指令面。

---

## 4. 通过标准

- 每个接口只属于一个所有权类别；
- MC 只承诺自己能做到的；
- 对端未定的，写“待谈”，不写死；
- 两个指令面不混；
- 不把 TaskState/FollowState/NaviState 当 MC 合同；
- 不把 `execute_speed_cmd` 当外部入口；
- 有 5–8 个可带去开会的问题。

---

## 5. 输出

只交：

`00_MC_INTERFACE_BOUNDARY.md`

不要写 `01_MC_MESSAGE_CATALOG.md` / `02_MC_STATE_AND_FAILURE.md`；等我确认边界后再进下一阶段。

---

## 6. 最短启动语

```text
你是 Collie 运控（MC）接口负责人，不是大脑/小脑领域设计负责人。只写 00_MC_INTERFACE_BOUNDARY.md，不写字段、不写实现、不替对端决定内部语义。

先读：
https://raw.githubusercontent.com/bgzou/motion-runner-arch-review-20261122/main/interface-design/00_INTERFACE_SCOPE_AND_MATRIX_v3.md
https://raw.githubusercontent.com/bgzou/motion-runner-arch-review-20261122/main/interface-design/APPENDIX_A_INTERNAL_API.md
https://raw.githubusercontent.com/bgzou/motion-runner-arch-review-20261122/main/interface-design/MC_INTERFACE_OWNERSHIP_MATRIX.md
https://raw.githubusercontent.com/bgzou/motion-runner-arch-review-20261122/main/interface-design/REVIEW_INTERFACE_STAGE1_V3.md

只交 00_MC_INTERFACE_BOUNDARY.md：
- MC 自有接口清单；
- 对端义务清单；
- MC-owned / peer-owned / platform-owned / reference-only 矩阵；
- 不写死清单（TaskState/FollowState/NaviState/IF-TS-14 主入口/取消入口/坐标/租期）；
- MC 边界图（对端灰盒）；
- 5–8 个对端问题；
- 非目标。

硬规则：大脑不直连 MC；动作/速度两面不混；TaskState/FollowState/NaviState 不是 MC 合同；mc/common/state 是 MC 唯一主动上行；E_STOP 只在 state_machine；execute_speed_cmd 只仿真/台架；未定写 TBD+owner+阶段。
```
