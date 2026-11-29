# Collie MC ↔ 大脑 / 小脑导航 / 跟随：接口设计包

> 复用现有仓库，不新建仓库、不重传 V1.3。  
> 本目录只放“接口设计”任务：外部系统接口 + 内部算法 API 附录。

## 从这里开始

1. [给 GPT 的接口设计任务书](PROMPT_FOR_GPT_INTERFACE_DESIGN.md)
2. [Stage 1 v2：接口范围与矩阵](00_INTERFACE_SCOPE_AND_MATRIX_v2.md)
3. [Stage 1 v2 审阅：90/100](REVIEW_INTERFACE_STAGE1_V2.md)
4. [内部算法 API 附录草案](APPENDIX_A_INTERNAL_API_OUTLINE.md)
5. [N 原文：跟随&导航系统接口文档 v1.0](input/follow_nav_interface_v1.0.md)

## 现有仓库输入

- `architecture/architecture-design.md`：产品 Topic/Service、场景链路
- `architecture/task-engine-and-state-machine.md`：IF-TS-01/03/11/14/15、TaskState
- `architecture/security-module-architecture.md`：IF-SEC-01/02/03/06、E_STOP 权威
- `v1.3/merged/Collie_MC_V1.3_Full_D0-D16_50Hz.md`：MC 内部边界、50Hz/200Hz/ZOH、P0
- `v1.3/REVIEW_V1.3.md`、`v1.3/ADR-25_策略频率50Hz.md`

## 关键边界

- 大脑不直连 MC，只经 `task/request`。
- 动作型任务走 `set_action/get_action`。
- 连续技能（follow/nav/RC/VR）走 `set_input_source + locomotion/velocity`。
- follow/nav 是小脑域执行器，不是 MC Runner。
- 状态 owner：`TaskState` task_engine；`FollowState` follow；`NaviState` nav；`McCommonState` MC；`SystemState/E_STOP` state_machine。
- N 原文是内部算法 API，不是外部合同；`execute_speed_cmd` 不得作为 MC 外部入口。

## 当前状态

- Stage 1 v2：**90/100**，边界基本通过。
- Stage 2 前必须：**真读 N 原文**、**写 APPENDIX_A_INTERNAL_API.md**。
- Stage 2 再写 `01_MESSAGE_CATALOG.md`、`02_STATE_MACHINES.md`。
- 不能上机：P0、50Hz WCET、HAL watchdog、双足/Q2B 资产未闭环。
