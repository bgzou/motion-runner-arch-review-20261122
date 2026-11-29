# Collie MC ↔ 大脑 / 小脑导航 / 跟随：接口设计包

> **定位**：从“整个系统接口设计”收敛为 **MC 运控接口负责人**视角：只定义 MC 自有合同、对端义务、未定项。  
> **不替** task_engine/follow/nav/brain 决定内部状态机、算法、任务仲裁。  
> **复用现有仓库**，不新建仓库、不重传 V1.3。

## 先看哪个

### 想补课：先读这份 prompt，让 GPT 生成讲义

[PROMPT_FOR_GPT_PRIMER.md](PROMPT_FOR_GPT_PRIMER.md)

生成的文件名：`00_PRIMER_FOR_NON_SOFTWARE.md`。  
给非软件背景读者：接口/Service/Topic/Message、外部接口 vs 内部 API、动作 vs 速度、五个状态、租约/看门狗、Twist/execute_speed_cmd、失败与安全。

### 想推进设计：用这份任务书

[PROMPT_FOR_GPT_MC_INTERFACE_STAGE1.md](PROMPT_FOR_GPT_MC_INTERFACE_STAGE1.md)

只交 `00_MC_INTERFACE_BOUNDARY.md`：MC-owned / peer-owned / platform-owned / reference-only，不写字段、不替对端拍板。

## 当前版本

- Stage 1 v3（系统上下文）：[00_INTERFACE_SCOPE_AND_MATRIX_v3.md](00_INTERFACE_SCOPE_AND_MATRIX_v3.md)
- Stage 1 v3 审阅（89/100，MC 适配 82）：[REVIEW_INTERFACE_STAGE1_V3.md](REVIEW_INTERFACE_STAGE1_V3.md)
- 内部算法 API 附录：[APPENDIX_A_INTERNAL_API.md](APPENDIX_A_INTERNAL_API.md)
- MC 所有权矩阵：[MC_INTERFACE_OWNERSHIP_MATRIX.md](MC_INTERFACE_OWNERSHIP_MATRIX.md)
- 参考原文：[input/follow_nav_interface_v1.0.md](input/follow_nav_interface_v1.0.md)

## 先看结论

- N 原文已读：23,649 bytes / 501 行。
- 内部 API 附录已交付：`execute_speed_cmd` 仅仿真/台架；产品走 `follow_local_path → Twist → VelocityPublisherAdapter → locomotion/velocity`。
- v3 作为系统接口上下文可用；但它是“系统级”，不是“MC 自有合同”。
- 下一份先写 `00_MC_INTERFACE_BOUNDARY.md`，暂不写 `01_MC_MESSAGE_CATALOG`。

## MC 自有 / 对端必须谈

| 类别 | 内容 |
|---|---|
| MC 自有 | `set_action/get_action`、`set_input_source/get_current_input_source`、`locomotion/velocity`、`mc/common/state`、输入源仲裁、唯一 HAL writer、本地保护 |
| 对端谈 | task_id/token、取消、TaskState 映射、IF-TS-14 物理入口、follow/nav source/频率/坐标、RC 优先级、HMI 订阅 |
| 不归 MC | TaskState/FollowState/NaviState 内部、任务仲裁、follow/nav 算法、平台 E_STOP、`execute_speed_cmd` |

## 现有仓库输入

- `architecture/architecture-design.md`
- `architecture/task-engine-and-state-machine.md`
- `architecture/security-module-architecture.md`
- `v1.3/merged/Collie_MC_V1.3_Full_D0-D16_50Hz.md`
- `v1.3/REVIEW_V1.3.md`
- `v1.3/ADR-25_策略频率50Hz.md`

## 不能上机

P0、50Hz WCET、HAL watchdog、双足/Q2B 资产仍未闭环；文档评审不等于实机批准。
