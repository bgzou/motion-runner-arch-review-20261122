# 附录 A：小脑跟随 / 导航内部算法 API

> Collie 接口设计 · Stage 1 v3 配套评审稿 · 2026-11-29
>
> 原始依据：[跟随&导航系统接口文档_v1.0.md](input/follow_nav_interface_v1.0.md)（下称 N；[在线原文](https://github.com/bgzou/motion-runner-arch-review-20261122/blob/main/interface-design/input/follow_nav_interface_v1.0.md)），全文 23,649 bytes / 501 行，Blob SHA `15eb5483106e7ebef6d086ba2c38d660b39af1a4`。已逐行读取。附录结构依据 [APPENDIX_A_INTERNAL_API_OUTLINE.md](APPENDIX_A_INTERNAL_API_OUTLINE.md)，系统边界依据 [Stage 1 v3](00_INTERFACE_SCOPE_AND_MATRIX_v3.md)。
>
> **定位：内部算法 API 说明，不是 MC 外部系统合同，不是新增 ROS Topic/Service，不是实现设计，也不是实机运动批准。**

标记约定：**【N 原文】** 表示 N 明确描述的类型、行为、配置或签名；**【本设计】** 表示 Collie 系统对接的边界裁决；**【待签】** 表示源文件不足以确定的约束。下文 Lxx 均为 N 原文行号，未验证算法实现或实测性能。原文配置值仅记录现有算法基线，不作为 Collie 实机限值。

## A.1 定位与边界

跟随、导航是 task_engine 授权的小脑技能执行器。它们消费感知、地图及定位数据，输出期望机体速度。MC 不拥有跟随目标识别、路径规划、局部跟踪或业务任务生命周期。

```mermaid
flowchart TB
    B[大脑] -->|task/request| T[task_engine]
    T -->|IF-TS-14 唯一逻辑生命周期契约| SK
    subgraph SK[小脑技能执行器：follow / nav]
        direction TB
        F[目标特征匹配及定位]
        G[全局参考路径]
        O[局部占据图]
        P[局部路径规划]
        V[follow_local_path]
        W[Twist：内部算法终点]
        A[VelocityPublisherAdapter：系统边界适配]
        F -.->|目标位置供技能编排| G
        G --> P
        O --> P
        O --> V
        P --> V --> W --> A
    end
    SK -->|FollowState / NaviState| T
    A -->|先 set_input_source 获权| M[MC：输入源仲裁及运动执行]
    A -->|持权后 locomotion/velocity| M
    T -->|独立动作型任务：set_action / get_action| M
    M -->|mc/common/state| T
    M -->|唯一关节命令路径| H[HAL / 设备]
    T -->|task/state| B
```

图中目标位置如何形成参考路径由技能域组织；N 定义函数签名，不规定跟随是否每帧调用全局规划。`VelocityPublisherAdapter` 是本设计规定的逻辑适配边界，并非 N 已存在的类、进程或可直接调用的 API。图中 IF-TS-14 为唯一逻辑契约，物理主入口按 Stage 1 v3 OP-01 待签。

| 边界 | 合同责任 | 明确不承担 |
|---|---|---|
| N 内部算法 API | 感知与定位数据组织、目标匹配、路径与速度计算 | 任务授权、输入源仲裁、全局状态、关节控制 |
| follow/nav 技能执行器 | 接受任务生命周期控制；组织算法；生成域状态、管理本域速度来源 | MC Runner、HAL 写入、全局 E_STOP |
| 速度适配边界 | 把内部 Twist 转成规范机体速度参考，关联合法来源与时效 | 生成额外控制面、绕过 MC 仲裁、宣布动作完成 |
| MC | 唯一运动执行边界；执行离散动作或持权连续速度；回报 McCommonState | 发布 TaskState、FollowState、NaviState 或第二份 SystemState |
| task_engine / state_machine | 前者拥有 TaskState，后者拥有 SystemState 和全局 E_STOP | 将业务任务或整机状态的控制责任转交给算法函数 |

**硬边界：** 产品算法链在 `follow_local_path` 的 `Twist` 输出处结束。N §10 的 `execute_speed_cmd` 只可保留为隔离的仿真/台架内部函数，不是产品运行入口，不得接入产品 HAL 或直接驱动真实机器人底盘。

## A.2 内部数据类型

以下为 N §1（L3–121）的 Python 内部类型。保留其字段、维度、单位及约束，仅为解释原有内部 API；不定义外部 proto/msg/srv 字段。

| 类型 | 原始表达与约束【N 原文】 | 所属域及对外边界【本设计】 | 原文 |
|---|---|---|---|
| `ReID` | `feature: List[float]`，长度 512，由 ReID 模型权重确定；用于余弦相似度匹配 | 跟随/感知；外观特征不进入 MC 合同 | L5–12、L144 |
| `ReIDLibrary` | `features: List[ReID]`；`capacity: int = 20`，构造期读取；模板数不超过容量，满库淘汰最旧模板 | follow；模板库维护不进入 MC | L14–21 |
| `ColorImage` | `width`、`height`（像素），`data: ndarray[uint8,(height,width,3)]`；RGB、行主序、数据形状一致 | 感知输入；N 现网 1280×720，不等于 Collie 相机签发值 | L23–31、L137 |
| `DepthImage` | `width`、`height`，`data: ndarray[uint16,(height,width)]`；毫米、行主序；与彩色图同分辨率；0 为无效深度 | 感知输入；需与彩色图同帧配对且逐像素对齐，不进入 MC 速度合同 | L33–41、L235–236 |
| `TargetMask` | `x,y,w,h` 为彩色图目标框左上角及尺寸（像素）；`data: ndarray[bool,(h,w)]`，True 表示目标，行主序，仅存框内掩码 | follow 内部目标区域；不等于系统候选目标话题的归一化框 | L43–53 |
| `MapPoint` | `x,y,z: float`，单位 m；z 当前不启用恒为 0 | 导航/跟随目标、路径、障碍位置；不是外部导航目标位姿的完整合同 | L55–63 |
| `RobotPose` | `position: MapPoint`；`yaw: float`（rad，绕 z 轴，逆时针为正）；z 恒为 0 | 定位/规划平面位姿，不等于 MC 全姿态或定位六自由度合同 | L65–72 |
| `PointCloud` | `points: List[MapPoint]`；已做高度窗过滤的障碍点，与位姿同坐标系 | 感知/局部规划；不进入 MC 业务速度合同 | L74–80 |
| `GridMap` | `resolution`（m/格）、`width/height`（格数）、`origin: MapPoint`（[0,0] 格角点世界坐标）、`occupancy: List[int]`（长度 width×height，行主序）；0 空闲、1 占据、2 未知，未知按不可通行 | 全局/局部占据图；不等同于 ROS OccupancyGrid 的编码，不直接发给 MC | L82–106 |
| `Twist` | `linear_x/y/z`（m/s）、`angular_x/y/z`（rad/s）；x 前进、y 左移、z 偏航逆时针为正；只启用 linear_x、linear_y、angular_z，其余恒零 | 算法输出；经 A.4/A.5 适配后才是 MC 外部速度参考 | L108–121 |

### A.2.1 坐标、单位与数据一致性

【N 原文】栅格索引为 `row × width + col`，格号到世界坐标为 `x = origin.x + col × resolution`，`y = origin.y + row × resolution`。反向公式为 `col = (x − origin.x) / resolution`，`row = (y − origin.y) / resolution`（L94–106）。N 的 origin 定义为格角点，全局规划输出点则为格中心（L249、L276）。两者不是同一约定，转换方须区分；N 未给出反向换算的离散取整及边界规则，不能擅自签发。

【N 原文】目标定位输出与输入 RobotPose 同坐标系（L235–243）；点云与位姿同坐标系（L321–322）；全局起终点、地图、输出路径同坐标系（L278）；局部跟踪中 traj、pose、occmap 同坐标系（L427–429）。RGB 与深度须由传感层完成逐像素对齐与近似时间同步，深度为毫米，掩码内全部无效深度按本帧未命中处理（L235–236）。

【待签】N 没有给出 `map`、`odom`、`base_link` 等具体 frame 名、机器人速度参考点、外参、形态变化时坐标变换或完整时间戳合同。Twist 的前/左/逆时针符号表达了算法方向，但不能单凭这几个注释推定四足、双足形态下的实际物理轴。Stage 1 v3 OP-02 需由定位、导航、跟随及 MC 共同确认，不能把 N 的 RobotPose 当成六自由度本体位姿或直接映射到 HAL。

## A.3 内部算法接口

以下签名按 N 原文记录，仅说明算法功能和调用边界，不新增外部服务。算法域内部可以有状态（如模板库、定位滤波），但其内部状态不是产品 TaskState 或 McCommonState。

| 函数及原文签名 | 调用职责及输出 | 失败 / 边界【N 原文】 | 原文 |
|---|---|---|---|
| `lock_target_feature(color_image: ColorImage, desc: str) -> Optional[ReID]` | 任务开始或换目标时锁定目标外观；成功特征由调用方写入库 | 描述为空或画面无匹配返回 None；换帧可重试，不抛异常 | §2 L123–144 |
| `match_target_feature(color_image: ColorImage, reid_library: ReIDLibrary) -> Optional[Tuple[TargetMask, ReID]]` | 逐帧匹配；输出目标局部掩码和当帧新特征 | 空库、未命中返回 None，进入丢失处理 | §3 L175–198 |
| `update_feature_library(reid: ReID, reid_library: ReIDLibrary) -> None` | 原地更新模板库；空库首写即初始化；满库淘汰最旧 | 未命中不调用，特征维度须一致；无返回值 | §4 L200–219 |
| `locate_target(mask: Optional[TargetMask], depth_image: DepthImage, pose: RobotPose) -> MapPoint` | 当帧命中输出卡尔曼平滑目标位置；短时未命中输出外推；超时冻结 | 无效深度可视为未命中；单帧异常保持上一拍输出，不中断流；返回值本身没有有效性或目标丢失状态 | §5 L221–245 |
| `plan_global_path(start_point: MapPoint, goal_point: MapPoint, grid_map: GridMap) -> GlobalPlanResult` | 全局静态地图路径；结果含内部 `err_code` 与 `path: List[MapPoint]`；无跨调用状态 | 非零码必为空路径；使用前判成功，不依赖点数判断业务到达；同输入同输出 | §6 L247–280 |
| `build_occmap(cloud: PointCloud, pose: RobotPose) -> GridMap` | 根据当拍位姿与过滤后点云构建滚动局部占据图；局部规划/循迹共用 | 空点云产生全未知图；剔除超量程和机身内点；未知不是空闲 | §7 L307–328 |
| `plan_local_path(ref_path: List[MapPoint], pose: RobotPose, occmap: GridMap) -> List[RobotPose]` | 参考路径引导下生成局部避障轨迹；只消费实时 occmap，不直接用全局地图 | 参考路径空、位姿非法、地图非法或完全被包围无法绕出时返回空轨迹 | §8 L345–367 |
| `follow_local_path(traj: List[RobotPose], pose: RobotPose, occmap: GridMap, last_cmd: Twist) -> Twist` | 计算三轴平面速度；自适应前视、障碍/转角降速、限加速度和限幅；调用方持有上一拍指令 | 首拍 last_cmd 全零；空轨迹或非法位姿逐步降至零速；碰撞阈值内立即输出零速；到达判定和调用周期归调用方 | §9 L413–438 |

### A.3.1 跟随：目标特征、目标位置与局部运动

```mermaid
flowchart LR
    C[ColorImage] --> L[lock_target_feature]
    L --> U[update_feature_library]
    U --> R[ReIDLibrary]
    C --> M[match_target_feature]
    R --> M
    M -->|命中：新 ReID| U
    M -->|TargetMask 或 None| P[locate_target]
    D[DepthImage / RobotPose] --> P
    P --> G[目标 MapPoint]
    G -.->|技能编排：生成参考路径| LP[plan_local_path]
    O[当拍 occmap] --> LP
    O --> F[follow_local_path]
    LP --> F --> W[Twist]
```

【N 原文】目标锁定、逐帧匹配、模板更新和位置定位是不同调用；目标定位 `lost_freeze_sec: 3.0`（L168–170）指由外推位置转为冻结位置。该参数不代表速度保持 3 s，不代表安全地继续追踪 3 s，也不代表 FollowState 的系统级丢失防抖时限。

【本设计】follow 必须管理目标有效性，并在丢失/定位异常等情况下决定是否停止供轨迹、减速或结束正常速度发布，同时报告自身域状态；不能从 `locate_target` 仍返回有限坐标推断目标仍被观测到。TaskState 的暂停/取消由 task_engine 决定。具体 FollowState 枚举与算法失败映射属于 Stage 2，不在此冻结。

### A.3.2 导航：全局规划、局部地图、局部轨迹与速度

```mermaid
flowchart LR
    S[起点 / 目标 / 静态 GridMap] --> G[plan_global_path]
    C[PointCloud / RobotPose] --> O[build_occmap]
    G -->|成功路径| P[plan_local_path]
    O --> P
    P -->|局部轨迹或空列表| F[follow_local_path]
    O --> F
    L[RobotPose / last_cmd] --> F
    F --> V[Twist]
```

【N 原文】全局规划的职责是地图上的路径拓扑，不负责 PCD 转栅格、时间最优或运动学可行性（L280）。成功时路径至少两点、输出点为格中心，末点可能是安全回撤后的落点，而非业务目标原始坐标；相邻点距离不超过约两个格边长（L249、L276）。局部规划输出的是 `List[RobotPose]`，不是已下发的关节或底盘执行指令。

原文全局规划结果码如下，仅为 `GlobalPlanResult.err_code` 的内部语义（L275），**不是 NaviState 枚举或 MC 外部错误码**。

| 原码 | N 语义 | 技能责任【本设计】 |
|---|---|---|
| 0 | 成功 | 校验路径及当前定位后继续局部规划；不判已到达 |
| 1 | 终点不可达 | 检查地图/目标；由导航域决定重规划或失败 |
| 2 | 终点图外或未知格 | 检查目标与地图覆盖 |
| 3 | 终点在障碍且无法安全调整 | 不生成有效运动参考，检查目标 |
| 4 | 起点非法 | 核对定位、地图及坐标一致性 |
| 5 | 地图非法 | 拒绝使用该地图 |
| 6 | 内部错误 | 保留错误现场，由导航域报告失败或处理 |

【待签】算法结果与 NaviState/TaskState 的具体映射、重试及终止条件由导航与 task_engine 确认；本附录不制定状态机。空点云产生全未知图（L309/L321）；不得因没有障碍点就当作可通行空间。

### A.3.3 原文配置及边界核对

记录与接口理解直接相关的原配置。它们属于 N 的构造参数，不等于 Collie 控制参数，不将数值直接带入 MC 安全限值。

| 配置 | 原文值及用途 | 需要核对的点 |
|---|---|---|
| `track_params.yaml`（L146–173） | `use_trt: true`，`scale_factor: 0.5`，`reid_threshold: 0.7`，`reid_library_size: 20`，`fov: 69.4`（度），`img_width: 1280`，`kf_process_noise: 0.01`，`kf_measurement_noise: 1.0`，`lost_freeze_sec: 3.0`，`rgbd_sync_slop: 0.1`（s）；模型目录缺失构造期报错 | 传感分辨率、实际标定、深度配对、模型版本和目标丢失决策归技能/感知域；同步容差并非速度 TTL |
| `planner_params.yaml`（L282–305） | `inflation_radius: 0.2` m，`downsample_step: 10` 格，`smooth_t_step: 0.3`，`goal_find_min_R: 0.5` m，`goal_safety_margin: 0.5` m，`max__search_nodes: 300000`；配置读取失败使用内置默认值并告警 | 地图分辨率、目标回撤、形态尺寸及定位误差需共同评估；保留原字段双下划线 |
| `occmap_params.yaml`（L330–343） | `resolution: 0.1` m/格，`window_size: 10.0` m，`body_rect: [0.7, 0.35]` m，`range_clip: [0.1, 100]` m，`down_sample: 1` | 机身尺寸、障碍高度窗、量程、局部图覆盖与实际传感器对应；不能视为双足/四足通用实配尺寸 |
| `teb_params.yaml`（L369–411） | `body_rect: [0.7,0.35]` m，`start_constraint: SOFT`，`safety_distance: 0.1` m，`max_path_points: 300`，`n_pose: 21`；A* 初始化、弹性带迭代与各权重为 N 局部规划参数 | 规划几何安全距离不是 MC 保护阈值；实际形态的足迹与可行速度由相关域确认 |
| `follower_params.yaml`（L440–472） | `lookahead_min/max/gain: 0.3/0.8/0.3`，`kp_v: 1.0`，`kp_w: 2.0`，`cruise_speed: 0.4` m/s，`max_speed: [0.4,0.2,0.6]`（m/s、m/s、rad/s），`max_acce: 0.4`；`near_dist/near_ratio: 0.8/0.75`，`urgent_dist/urgent_ratio: 0.5/0.5`，`turn_angle/turn_ratio: 0.5/0.6`，`collision_threshold: 0.15` m，`min_cruise: 0.05` m/s | 原注释将三轴同一个加速度值标作 m/s²（L457–458），偏航加速度应有独立的物理单位语义，原文未说明换算；实际 dt 由构造期固定但未给数值。待技能团队确认，不直接复制到 MC |
| `drive_params.yaml`（L492–501） | `clamp_limit: [1.5,4.0,3.0]`（m/s、m/s、rad/s），`watchdog_timeout: 10` s，`kinematics: mecanum` | 仅记录隔离仿真/台架原算法配置；三项均不是产品 MC 外部合同或安全参数 |

### A.3.4 `follow_local_path` 的首拍、空轨迹和断流

| 情况 | N 已定义的行为 | 系统适配边界【本设计】 |
|---|---|---|
| 新算法调用序列首拍 | `last_cmd` 为全零 Twist（L430） | 仅表示算法初始参考；不能据此认定本体静止或已获权 |
| 正常跟踪 | 三轴限幅、限加速度；障碍距离和转角降速（L415/L436） | 有效速度参考仍须受 MC 控制权和保护约束；不将其作为物理执行确认 |
| 空轨迹或非法位姿 | 按加速度上限逐步降到零（L415/L427） | 该行为依赖函数仍被调用。调用方决定目标丢失、到达、停止供轨迹和域状态；MC 独立负责过期保护 |
| 障碍距离低于碰撞阈值 | 当拍输出零速（L415/L436/L468–469） | 零速是期望值，不是已停稳，更不是全局 E_STOP |
| 目标丢失/轨迹供给停止 | 调用方停止供轨迹，空轨迹语义降零；到达判定归调用方（L438） | 技能继续执行合法退出，停止正常参考并释放控制权；task_engine 结合 MC 事实结算 |
| 整个技能节点不再运行或链路断开 | §9 不保证继续调用；§10 原执行函数使用 10 s 断流看门狗（L476/L497–498） | 产品路径不调用 §10；MC 独立检测控制权或速度时效失效，不能等待算法降零或 10 s 看门狗 |

## A.4 执行适配：从内部 Twist 到产品 MC

**【本设计】唯一产品执行路径：**

```mermaid
flowchart LR
    F[follow_local_path] --> V[Twist]
    V --> A[VelocityPublisherAdapter]
    T[task_engine 任务授权] --> S[follow/nav 申请 set_input_source]
    S -->|MC 实际授予有效控制权| A
    A -->|规范且新鲜的速度参考| P[/robot/mc/locomotion/velocity]
    P --> M[MC 运动执行]
    V -.->|隔离仿真/台架专用，不进入产品链| E[execute_speed_cmd]
    E --> D[隔离模拟底盘或台架环境]
```

| 边界步骤 | 责任与必要条件 |
|---|---|
| 1. 技能授权 | task_engine 经 IF-TS-14 控制 follow/nav 生命周期。大脑仅经 task/request 请求任务；不能通过算法函数直接获得运动权。 |
| 2. 申请控制权 | follow/nav 通过现有 `set_input_source` 申请；受理不等于已持权。拒绝、未授权或撤权时不得发布有效运动参考。RC 作为授权速度源复用同一接口，不创建 Task。 |
| 3. 输出适配 | `VelocityPublisherAdapter` 表示逻辑适配责任，将 Twist 映射为已有 locomotion/velocity 语义，补足来源、顺序、时效、坐标和档位；不定义类结构、线程或序列化。 |
| 4. MC 执行 | MC 是运动参考接纳与实际执行的唯一责任方；速度输出不能绕过输入源仲裁；动作型任务只走 set_action/get_action，不通过 Twist 触发站起或变形。 |
| 5. 停止及状态 | 技能报告 FollowState/NaviState，task_engine 持有 TaskState，MC 只通过 mc/common/state 主动上报实际运动事实。安全退出与释放条件须满足 Stage 1 v3。follow/nav 直接订阅该话题是否获批仍见 I14/OP-07，不假定已存在。 |

N §10 原函数签名为 `execute_speed_cmd(cmd: Twist) -> None`（L481）；它对收到的指令二次限幅后执行，**不仲裁来源**（L476–488）。在 Collie 产品链上禁止使用该函数，即使传入的是零速或已限幅速度。隔离台架/仿真也不得利用该接口绕过真实产品保护链。

## A.5 映射与冲突

### A.5.1 Twist → LocomotionVelocity 语义映射

下表名称引用附录草案和任务书的语义名称，不是最终外部消息字段定义。外部 schema、类型宽度、单位绑定、默认值、枚举和 QoS 留待 Stage 2。

| N 的内部 Twist 分量 | 原始单位 / 正方向 | 对应产品速度语义【本设计】 |
|---|---|---|
| `linear_x` | m/s；正=前进 | `forward_velocity`：前向速度 |
| `linear_y` | m/s；正=左移 | `lateral_velocity`：侧向速度 |
| `angular_z` | rad/s；正=逆时针 | `angular_velocity`：偏航角速度 |
| `linear_z` | m/s；未使用恒零 | 不进入外部平面速度合同 |
| `angular_x` | rad/s；未使用恒零 | 不进入外部平面速度合同 |
| `angular_y` | rad/s；未使用恒零 | 不进入外部平面速度合同 |

【本设计】以上是符号与物理量对应关系。目标形态的可达速度方向、参考坐标系及参考点待 OP-02 确认；不可在未知形态时直接将分量当作实际关节或轮速。N 原文仅给内部三轴限幅和二次限幅，不将这些值复制为 MC 限制。未使用分量应满足 N 恒零约定；不为其增加外部运动自由度。

### A.5.2 外部合同必须具备而 Twist 不具备的语义

| 必需语义（任务书名称） | 用途与责任边界 | 本阶段未冻结 |
|---|---|---|
| `source` | 标识合法的速度来源；MC 核验是否为当前有效持权来源 | 身份绑定、授权凭据和实际字段定义 |
| `seq` | 识别重复、乱序参考，避免旧参考替换新参考 | 序列范围、重启边界、比较规则 |
| `stamp` | 表示样本时间，支持新鲜度判断 | 时间基准、同步和跨主机规则 |
| `frame` | 说明速度参考坐标系和方向约定 | 实际 frame 名、参考点、形态转换 |
| `TTL` | 限制速度样本有效期；超时不得继续正常非零运动 | 具体时限、拒绝及失效判据 |
| `level` | 外部速度档位/级别语义；须由产品合同解释，不是算法 Twist 的数值本身 | 取值、含义以及与权限和限速的关系 |

这些语义均须在 Stage 2 外部合同中落实；命名仅为待签语义标签。`source` 或 `level` 的存在不能替代 MC 实际授予控制权。控制权授权/租期与样本时效为两种约束，不能以新的速度样本伪造授权。N 的 Twist 既不包含这些语义，也不证明权限或安全许可。

### A.5.3 原文冲突及处置总表

| N 原文写法及行号 | 冲突或缺口 | 本设计处理 |
|---|---|---|
| `execute_speed_cmd`，L474–490；直接驱动底盘，超限二次限幅，不仲裁来源 | 与 MC 唯一运动输出及控制权合同冲突 | 禁止产品链调用，仅隔离仿真/台架内部函数；不新增 MC 服务 |
| `watchdog_timeout: 10`，L497–498 | 原执行函数断流 10 s 输出零速，不是 ControlLease，更不是样本 TTL 或设备级保护时限 | 原配置仅记录；Stage 1 的 1000 ms 为产品讨论基线，MC V1.3 初值 500 ms/续租 ≤150 ms 尚待签，HAL watchdog 15 ms 和 SafetyLease 30 ms 属不同保护层；不改变 V1.3 |
| `kinematics: mecanum`，L499–500 | 将当前算法执行底盘类型写死，不能代表 Collie 轮足/双足 | 机器人描述（RobotDescription）及形态配置决定运动学参数；系统接口只传规范速度参考，不定义底盘模型/执行代码 |
| `Twist`，L108–121；原限幅 L455–458、L495–496 | 内部速度量无来源、序列、时间、frame、TTL、level，也不能证明已执行 | 经适配边界映射三个平面分量并补足外部语义；MC 独立核验；限值需另签 |
| `follow_local_path`，L413–438 | 首拍全零、空轨迹降零不等于实际停稳；断流时可能不再调用 | 产品算法止于 Twist；速度时效与 MC 停止确认独立；保留现有失败责任 |
| `locate_target`，L223–243；`lost_freeze_sec: 3.0`，L170 | 坐标冻结可能仍有有限位置输出，不能证明目标有效或允许运动 | follow 单独管理目标有效性和域状态；不将 3 s 作为租期或强制继续运动时长 |
| `GridMap`，L82–106；`RobotPose`，L65–72 | 平面规划和内部地图约定不能替代系统 TF、定位或运动参考合同 | 保留内部类型，坐标和形态相关转换待签；不直接作为 MC 运动命令 |
| N 全文 L1–501 | 无 task_engine、系统任务授权、输入源租约、五类权威状态或全局 E_STOP 合同 | 由现有 L1–L4 接口分层补足；不扩展 N 为系统任务/运动服务 |

### A.5.4 对外接口关系（非消息目录）

| Stage 1 v3 接口 | 内部来源与责任 |
|---|---|
| I04/I05 · IF-TS-14 | 技能生命周期；不是 N 算法函数的直接外部暴露；物理主入口待 OP-01 签发 |
| I10 · set_input_source | 技能申请/释放运动控制权；RC 同面，不创建 Task |
| I11/I12 · locomotion/velocity | `follow_local_path → Twist → VelocityPublisherAdapter` 的唯一产品速度输出 |
| I06/I07 · follow/state、navi/state | 由各技能执行器从域内事实生成；不是算法内部结果码原样透传；MC 不代发 |
| I14 · mc/common/state | MC 权威实际运动事实；状态聚合归 task_engine；额外只读订阅需签发 |
| I03 · task/state | task_engine 独有的业务任务状态；不将 ReID 命中、路径成功或参考零速等同任务完成 |
| I19 · system/state | state_machine 独有全局状态/E_STOP；算法冻结、停止和碰撞零速不生成 E_STOP |

## A.6 非目标与待确认边界

本附录只记录 N 原始内部数据类型、函数签名、行为和产品适配边界。不定义 MC Runner、HAL、MC 内部安全实现或平台安全协议；不制定任务/技能状态机、外部 proto/msg/srv 字段、系统错误码、QoS、代码、运动学求解器或实际控制参数。MC V1.3 的 50 Hz 策略/Worker、200 Hz RT/ZOH、1 kHz HAL/PD、P0 `can_exit`、WCET、HIL 和禁止上机边界均维持不变。

后续联合确认只引用 Stage 1 v3 已有待决项：OP-01（IF-TS-14 主入口）；OP-02（坐标、参考点、形态和单位）；OP-03（速度频率、TTL 与租期）；OP-05/07（算法结果到域状态、终态、丢失及状态订阅）；OP-08（技能团队确认 N 类型、配置和适配边界）。不以本附录预先裁决这些问题。

**阶段闸门：** N 原文核验及独立附录已交付，等待与 `00_INTERFACE_SCOPE_AND_MATRIX_v3.md` 一起确认。未开始 Stage 2，不提交 `01_MESSAGE_CATALOG.md` 或 `02_STATE_MACHINES.md`。文档评审不构成实机运动批准。
