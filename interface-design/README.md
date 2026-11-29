# Collie MC ↔ 大脑 / 小脑导航 / 跟随：接口设计归档

> **归档对象**：GPT Stage 1 v1/v2/v3 + MC 边界 + 补课讲义；当前主版本：MC 边界与讲义  
> **参考输入**：`跟随&导航系统接口文档_v1.0.md`（23,649 bytes，501 行）  
> **v3 审阅**：[REVIEW_INTERFACE_STAGE1_V3.md](REVIEW_INTERFACE_STAGE1_V3.md)（89/100，MC 适配 82）  
> **MC 边界**：[00_MC_INTERFACE_BOUNDARY.md](00_MC_INTERFACE_BOUNDARY.md)（94/100）  
> **补课讲义**：[00_PRIMER_FOR_NON_SOFTWARE.md](00_PRIMER_FOR_NON_SOFTWARE.md)（93/100）  
> **本轮审阅**：[REVIEW_MC_BOUNDARY_AND_PRIMER.md](REVIEW_MC_BOUNDARY_AND_PRIMER.md)  
> **你的学习路线**：[READING_GUIDE_FOR_MC_OWNER.md](READING_GUIDE_FOR_MC_OWNER.md)  
> **内部 API 附录（正式）**：[APPENDIX_A_INTERNAL_API.md](APPENDIX_A_INTERNAL_API.md)  
> **MC 所有权矩阵**：[MC_INTERFACE_OWNERSHIP_MATRIX.md](MC_INTERFACE_OWNERSHIP_MATRIX.md)

## 1. 文件

```text
source/00_INTERFACE_SCOPE_AND_MATRIX.md        GPT Stage 1 v1 原文
source/00_INTERFACE_SCOPE_AND_MATRIX_v2.md     GPT Stage 1 v2 原文
source/00_INTERFACE_SCOPE_AND_MATRIX_v3.md     GPT Stage 1 v3 原文
source/APPENDIX_A_INTERNAL_API.md              正式内部算法 API 附录
source/00_MC_INTERFACE_BOUNDARY.md             GPT MC 接口边界
source/00_PRIMER_FOR_NON_SOFTWARE.md           GPT 非软件背景补课讲义
source/跟随&导航系统接口文档_v1.0.md           参考输入（原样）
source/PROMPT_FOR_GPT_INTERFACE_DESIGN.md      系统级任务书
source/PROMPT_FOR_GPT_MC_INTERFACE.md         MC 接口负责人版任务书
source/PROMPT_FOR_GPT_PRIMER.md               非软件背景补课讲义任务书
source/PROMPT_FOR_GPT_MC_INTERFACE_STAGE1.md  下一步 MC 边界任务书
REVIEW_INTERFACE_STAGE1.md                     v1 审阅意见（88/100）
REVIEW_INTERFACE_STAGE1_V2.md                  v2 审阅意见（90/100）
REVIEW_INTERFACE_STAGE1_V3.md                  v3 审阅意见（89/100，MC 适配 82）
REVIEW_MC_BOUNDARY_AND_PRIMER.md               本轮边界/讲义审阅（94/93）
READING_GUIDE_FOR_MC_OWNER.md                  你的审阅/学习路线
APPENDIX_A_INTERNAL_API_OUTLINE.md             附录结构草案（v1）
MC_INTERFACE_OWNERSHIP_MATRIX.md               MC-owned / peer-owned / platform-owned 矩阵
MANIFEST.csv / SHA256SUMS.txt                  归档清单与校验
```

## 2. 结论

- **外部系统接口**：大脑只经 `task/request`；follow/nav 经 `set_input_source + locomotion/velocity` 驱动 MC；动作型走 `set_action/get_action`；状态各有唯一 owner。
- **内部算法 API**：`ReID/GridMap/Twist/plan/follow/execute_speed_cmd` 只作附录；`execute_speed_cmd` **不是** MC 外部入口；10s 看门狗不能替代 MC 1000ms 源租期/15ms HAL watchdog；`mecanum` 不能写死。
- **Stage 1 的问题**：GPT 自述 N 原文未读；IF-TS-14 物理绑定表缺失；附录 A 还没有正式写。
- **下一步**：Stage 2 前补读 N 原文 + 写附录 A + 写 IF-TS-14 绑定表，然后写消息目录/状态机。

## 3. 不能上机

P0、50Hz WCET、HAL watchdog、双足/Q2B 资产仍未闭环；本归档只评接口文档，不是功能安全或 HIL 结论。
