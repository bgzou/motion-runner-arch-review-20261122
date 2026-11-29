# 审阅意见：Collie MC ↔ 大脑 / 小脑导航 / 跟随 · Stage 1 v2

**对象**：`00_INTERFACE_SCOPE_AND_MATRIX (1).md`（33,793 bytes，2026-11-29 11:13）  
**对比**：v1（24,710 bytes）  
**参考**：`跟随&导航系统接口文档_v1.0.md`（23,649 bytes，501 行）  
**结论**：**v2 明显改进，评分 90/100；但 N 原文仍未读、内部 API 附录仍未写，Stage 2 暂不能开始。**

---

## 1. v2 比 v1 强在哪

1. **HAL 进入边界图**：`EX → HAL`、`HAL → EX`，并明确 HAL 不接 follow/nav/RC 业务命令。
2. **矩阵从 22 行扩到 29 行**：补了 `follow/task_ctrl`、`set_follow_task_biped`、`navi/set_task`、`navi/load_map`、`odom/status`、`task/cancel` 等兼容/边界项。
3. **新增 5.1 IF-TS-14 逻辑契约与候选物理绑定**：`executor/ctl` 与 `follow/task_ctrl`/`navi/set_task` 的关系有了明确表，不再只藏在冲突段。
4. **新增 8.3 失败责任边界**：目标丢失、定位不可信、RC 抢占、取消超时、急停、伪造/乱序、低电/过热，都有“检测方/反应方/记录责任”。
5. **新增 Stage 1 自查**：明确“N 原文核验未通过”“评审裁决/实机批准未通过”，没有假装闭环。
6. **`mecanum` 冲突已补**：Stage 1 明确“运动学由机器人描述/形态配置决定”，不再把底盘模型写进接口。
7. **`Twist` 冲突更清楚**：保留内部六维速度数学量；外部只允许平面速度参考，坐标/单位/类型待签。
8. **OP-01–08 更具体**：物理端点、坐标系、ControlLease、RC 抢占、取消/终态、急停、NaviState、N 缺失，逐项有 owner。

**评分从 88 提到 90。**

---

## 2. 仍然不能进 Stage 2 的两个硬门槛

### 2.1 N 原文仍未读

v2 §1 自己写：

> `N`：未取得全文和哈希；仅依据本次明确给出的信息登记冲突；类型、签名、单位待原文复核。  
> `N` 未随本轮上传，无法核验其实际字节数。H 开头和 §1/§5 称 N 为 23,649 bytes，§10 却称为 0 字节，二者矛盾；不能用 H 的摘要代替 N 原文。

这非常诚实，但也意味着：

- `Twist` 六维的具体单位/坐标系/限幅，没有按 N 原文核对；
- `execute_speed_cmd` 的“不仲裁来源、一律执行”没有逐行核对；
- `watchdog_timeout: 10` 没有按 N 原文确认；
- `kinematics: mecanum` 没有按 N 原文确认；
- `follow_local_path` 的输入输出/首拍/断流没有按 N 原文核对。

**Stage 2 前必须把 N 原文作为附件/粘贴给 GPT**，并更新输入记录为“已读 23,649 bytes / 501 行”。

### 2.2 还没有“内部 API 附录”

v2 的 §8.1 只是冲突表，不是你要的“流程内部 API 附录”。

你要的附录应单独存在，结构已在：

[APPENDIX_A_INTERNAL_API_OUTLINE.md](APPENDIX_A_INTERNAL_API_OUTLINE.md)

至少包含：

```text
A.1 定位：内部算法 API，不是 MC 外部合同
A.2 数据类型：ReID/ReIDLibrary/ColorImage/DepthImage/TargetMask/MapPoint/RobotPose/PointCloud/GridMap/Twist
A.3 算法：lock/match/update/locate/plan_global_path/build_occmap/plan_local_path/follow_local_path
A.4 执行适配：follow_local_path → Twist → VelocityPublisherAdapter → locomotion/velocity
A.5 映射/冲突：Twist→LocomotionVelocity、10s≠MC 租期、mecanum 参数化、缺 source/seq/stamp/frame/TTL
A.6 非目标
```

**结论**：外部接口矩阵和内部 API 附录必须分开；v2 只做了前者。

---

## 3. 还需要在 Stage 2 解决的

1. **IF-TS-14 物理主入口**：v2 5.1 仍是“候选绑定”，OP-01 未拍板；Stage 2 必须选主入口，或明确 `executor/ctl` 是唯一逻辑契约、物理服务是域内映射。
2. **ControlLease 1000ms vs 500/150ms**：OP-03 未定；Stage 2 写时效字段前必须定，否则 `set_input_source`/velocity TTL/取消时限无法闭合。
3. **I04/I05 同编号 IF-TS-14 的两个逻辑端点**：已说明“逻辑绑定”，但 Stage 2 要明确是否保留 `follow/task_ctrl`/`navi/set_task` 作为物理服务。
4. **I14 `mc/common/state` 消费者**：v2 仍写 task_engine/follow/nav/安全模块；产品表主要是 task_engine/HMI/platform Safety。follow/nav 是否订阅要核实，不要默认。
5. **I23 `task/cancel` 与 I02 `task/control`**：v2 标 I23 为兼容候选；Stage 2 要明确是否保留，不要让取消有两个入口。
6. **`TaskState ≥10 Hz`**：v2 已标目标；Stage 2 要标证据等级，不要说成实测。
7. **`GitHub 403` 过程信息**：可保留脚注，但不要占正文结论。

---

## 4. 评分

| 维度 | 满分 | 得分 | 说明 |
|---|---:|---:|---|
| 角色边界 | 15 | 14 | HAL/平台/小脑/MC 分清 |
| 两指令面 | 15 | 15 | 动作 vs 连续速度清楚 |
| 接口矩阵 | 15 | 14 | 29 行，兼容/边界项到位 |
| 状态所有权 | 15 | 14 | 六状态 owner 清楚 |
| 时序/失败 | 10 | 9 | 四条链 + 8.3 责任表 |
| 冲突处理 | 10 | 9 | execute/10s/Twist/mecanum 都覆盖 |
| 未决项 | 10 | 8 | OP 具体，但 N/物理入口未闭 |
| 可进入 Stage 2 | 10 | 7 | N 原文/附录仍是硬门槛 |
| **合计** | **100** | **90** | 不重写，补两项即可 |

---

## 5. 下一步

**Stage 2 前只做两件：**

1. 把 N 原文给 GPT，更新输入记录；
2. 写 `APPENDIX_A_INTERNAL_API.md`（按现有附录草案展开）。

Stage 2 交付：

- `01_MESSAGE_CATALOG.md`
- `02_STATE_MACHINES.md`
- `APPENDIX_A_INTERNAL_API.md`

然后才进入 Stage 3 的失败/时序/安全/测试。

**不能上机**：P0、50Hz WCET、HAL watchdog、双足/Q2B 资产仍未闭环；本审阅只评接口文档，不是功能安全或 HIL。
