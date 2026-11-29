# 附录 A（草案）：小脑跟随/导航内部算法 API（非外部合同）

> 来源：`跟随&导航系统接口文档_v1.0.md`（23,649 bytes，501 行）  
> 定位：**内部算法包 API**，不是 MC 外部接口，不是 ROS Topic/Service 合同。  
> 用途：说明 follow/nav 内部怎么拆、内部数据结构是什么、如何适配到外部 `set_input_source + locomotion/velocity`。

---

## A.1 定位与边界

本附录只回答：

- follow/nav 内部有哪些数据类型；
- 内部算法函数输入/输出是什么；
- 这些内部量如何映射到外部 MC 合同；
- 哪些内部能力**不能**直接暴露给 MC/大脑。

**不回答**：

- MC 的 `set_action` / `set_input_source` / `velocity` / `McCommonState` 字段；
- TaskState / FollowState / NaviState 状态机；
- 任务仲裁、取消、E-stop；
- HAL/Runner/实时实现。

**硬边界**：`execute_speed_cmd` 不是 MC 外部入口；外部执行只走 `set_input_source + locomotion/velocity`。

---

## A.2 内部数据类型

| 类型 | 含义 | 归属 | 外部等价/处理 |
|---|---|---|---|
| `ReID` | 目标外观特征向量（512 维） | follow/感知 | 不暴露给 MC；留在目标跟踪域 |
| `ReIDLibrary` | 已存目标特征模板，容量 20 | follow | 不暴露给 MC |
| `ColorImage` | RGB 图像 | 传感/感知 | 不进入 MC 合同 |
| `DepthImage` | 深度图（mm） | 传感/感知 | 不进入 MC 合同 |
| `TargetMask` | 目标框+局部掩码 | follow | 不进入 MC 合同 |
| `MapPoint` | 米制三维点（z=0） | 导航/跟随 | 外部目标点用 `PoseStamped`/导航合同 |
| `RobotPose` | 位置+yaw | 定位/导航 | 外部用定位/导航状态；MC 不拥有 |
| `PointCloud` | 高度过滤后的障碍点 | 感知 | 不进入 MC 合同 |
| `GridMap` | 占据栅格图 | 导航/局部规划 | 不进入 MC 合同 |
| `Twist` | 线速度/角速度 | 内部算法 | **映射**到外部 `LocomotionVelocity`，不是直接外部类型 |

### A.2.1 Twist → LocomotionVelocity 映射

| 内部 `Twist` | 外部 `locomotion/velocity` | 说明 |
|---|---|---|
| `linear_x` | `forward_velocity` | 正=前进 |
| `linear_y` | `lateral_velocity` | 正=左移 |
| `angular_z` | `angular_velocity` | 正=左旋 |
| `linear_z` | 不使用 | 必须为 0/不传 |
| `angular_x` | 不使用 | 必须为 0/不传 |
| `angular_y` | 不使用 | 必须为 0/不传 |

外部还必须补：`source`、`seq`、`stamp`、`frame`、`ttl`、`level`（字段以最终 `robot_msgs` 为准）。`Twist` 本身**不能**证明来源、时效、坐标系或控制权。

---

## A.3 内部算法接口

| 接口 | 输入 | 输出 | 归属 | 失败/边界 |
|---|---|---|---|---|
| `lock_target_feature` | `ColorImage`、`desc` | `ReID`/None | follow 初始化 | 描述无匹配返回 None；不抛异常 |
| `match_target_feature` | `ColorImage`、`ReIDLibrary` | `(TargetMask, ReID)`/None | follow 逐帧 | 空库/未命中 None |
| `update_feature_library` | `ReID`、`ReIDLibrary` | 无 | follow | 库满淘汰最旧；原地更新 |
| `locate_target` | `TargetMask`/None、`DepthImage`、`RobotPose` | `MapPoint` | follow | 遮挡外推；超时冻结；不抛异常 |
| `plan_global_path` | `start`、`goal`、`GridMap` | `GlobalPlanResult` | nav 全局 | 错误码 0–6；失败空路径 |
| `build_occmap` | `PointCloud`、`RobotPose` | `GridMap` | nav/局部 | 空点云→全未知；窗口随位姿 |
| `plan_local_path` | `ref_path`、`pose`、`occmap` | `List[RobotPose]` | nav 局部 | 空列表=失败；障碍完全包围 |
| `follow_local_path` | `traj`、`pose`、`occmap`、`last_cmd` | `Twist` | 局部速度 | 空轨迹逐步降零；碰撞阈值零速 |

**内部算法链**：

```text
follow: ReID → TargetMask → MapPoint → follow_local_path → Twist
nav:    GridMap → plan_global_path → plan_local_path → follow_local_path → Twist
```

**内部链止于 `follow_local_path` 的 `Twist`。**  
之后必须经过：

```text
Twist → VelocityPublisherAdapter → /robot/mc/locomotion/velocity
         ↑
   set_input_source（source/priority/timeout）
```

---

## A.4 不能暴露的内部能力

| 内部能力 | 为什么不能直接外部化 |
|---|---|
| `execute_speed_cmd(cmd)` 直接驱动底盘 | 绕过 MC 输入源仲裁、唯一 writer、SafetyLease、HAL 合同 |
| `watchdog_timeout: 10s` | 不能替代 MC 源租期 1000ms / HAL 15ms；10s 只能作算法层兜底 |
| `kinematics: mecanum` | Collie 是轮足机器人；运动学由 RobotDescription/底盘配置决定，不能写死 |
| `Twist` 直接当 Topic | 缺 `source/seq/stamp/frame/TTL`；无法证明控制权/新鲜度 |
| `ReID/GridMap/PointCloud` | 感知/规划数据，不是 MC 运动合同 |
| `plan_global_path`/`plan_local_path` | 导航算法，不是 MC Runner/实时控制 |

---

## A.5 与外部接口的关系

| 外部接口 | 内部来源 | 适配责任 |
|---|---|---|
| `/robot/mc/set_input_source` | follow/nav 申请控制权 | 技能执行器 → MC；source/priority/timeout |
| `/robot/mc/locomotion/velocity` | `follow_local_path → Twist` | `VelocityPublisherAdapter` 补齐 source/seq/stamp/frame/TTL/level |
| `/robot/follow/state` | follow 内部状态 | follow 发布；不由 MC 代发 |
| `/robot/navi/state` | nav 内部状态 | nav 发布；不由 MC 代发 |
| `/robot/mc/common/state` | MC 运动事实 | MC 发布；不回传内部算法 |
| `/robot/task/executor/ctl` | task_engine → follow/nav 生命周期 | 外部合同；不是 `execute_speed_cmd` |

---

## A.6 待补（Stage 2）

1. `Twist` 每个分量的单位/坐标系/限幅/加速度；
2. `VelocityPublisherAdapter` 的 `source/seq/stamp/frame/TTL` 规则；
3. `kinematics` 从 `mecanum` 改为 Collie 参数；
4. `follow_local_path` 的 `last_cmd` 首拍/断流/零速规则；
5. `plan_global_path` 错误码 0–6 与导航 `NaviState` 的映射；
6. `FollowState` 0–7 与内部丢失/重捕/冻结的映射；
7. `execute_speed_cmd` 只保留为**仿真/台架内部函数**，不进入产品接口。

---

## A.7 一句话

**这份文档是“小脑跟随/导航算法包”的内部 API 附录；外部只认 `set_input_source + locomotion/velocity`，不认 `execute_speed_cmd`。**
