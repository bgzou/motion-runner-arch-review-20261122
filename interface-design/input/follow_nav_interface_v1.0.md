# 跟随&导航系统接口文档_v1.0

## 1. 通用数据类型

```python
@dataclass
class ReID:
    feature: List[float]  # 特征向量，长度 = 512，由 model_dir 下 ReID 模型权重决定（见 2）
```


REID 特征向量，目标外观的数值表达，余弦相似度比对用。

```python
@dataclass
class ReIDLibrary:
    features: List[ReID]  # 已存模板，len(features) ≤ capacity，库满淘汰最旧
    capacity: int = 20    # 模板容量上限；实现构造期从配置文件读取，不经接口传递
```

REID 库，目标外观模板集合；容量上限由环境参数 reid_library_size 设定。

```python
@dataclass
class ColorImage:
    width: int   # 图像宽（像素列数）
    height: int  # 图像高（像素行数）
    data: ndarray[uint8, (height, width, 3)]  # RGB 像素值，行主序（第 r 行 c 列像素 = data[r, c]）
```

彩色图像，RGB 三通道像素网格；data 形状须与 width、height 一致。

```python
@dataclass
class DepthImage:
    width: int   # 图像宽（像素列数）
    height: int  # 图像高（像素行数）
    data: ndarray[uint16, (height, width)]  # 深度值（毫米），行主序（第 r 行 c 列像素 = data[r, c]）
```

深度图像，逐像素深度（毫米），与彩色图像同分辨率；data 形状须与 width、height 一致。

```python
@dataclass
class TargetMask:
    x: int  # 框左上角像素列（彩色图像坐标系）
    y: int  # 框左上角像素行
    w: int  # 框宽（像素列数）
    h: int  # 框高（像素行数）
    data: ndarray[bool, (h, w)]  # 框内局部掩码，行主序（第 r 行 c 列 = data[r, c]），True = 目标
```

目标掩码，标记当帧目标的像素级命中区域：框给出命中区域在图像中的位置与范围，data 只存框内掩码，与全图掩码信息等价、省去框外全零区。

```python
@dataclass
class MapPoint:
    x: float  # 米
    y: float  # 米
    z: float  # 高度（米）；当前版本不启用，恒为 0，字段为三维扩展预留
```

三维位置点（米），路径点、障碍点、目标位置的统一表达。

```python
@dataclass
class RobotPose:
    position: MapPoint  # 位置（x、y 平面移动；z 不启用，恒为 0）
    yaw: float          # 朝向角（弧度，绕 z 轴，正 = 逆时针）
```

机器人位姿，位置与朝向的组合；机器人当前位姿与局部轨迹点的统一表达。

```python
@dataclass
class PointCloud:
    points: List[MapPoint]  # 实时点云障碍点（已完成高度窗过滤），与位姿同坐标系
```

实时点云数据（已完成高度窗过滤的障碍点）。

```python
@dataclass
class GridMap:
    resolution: float  # 米 / 格
    width: int         # 横向格数
    height: int        # 纵向格数
    origin: MapPoint   # 地图参考点（栅格 [0, 0] 处格子的角点）世界坐标，z 不启用，恒为 0
    occupancy: List[int]  # 长度 = width × height；逐格占据值：0 = 空闲可通行、1 = 占据（不可通行）、2 = 未知（按不可通行消费）；行主序（第 r 行 c 列 = occupancy[r × width + c]）
```

栅格地图（占据栅格图），全局静态地图与局部滚动窗口共用本结构。

格号 =（行号 row，列号 col），行号取值 0 ~ height − 1、列号取值 0 ~ width − 1，与 occupancy 索引的关系：index = row × width + col；格号不是存储字段，由世界坐标经换算得到。

格号 → 世界坐标：

x = origin.x + col × resolution

y = origin.y + row × resolution

世界坐标 → 格号：

col = (x - origin.x) / resolution

row = (y - origin.y) / resolution

```python
@dataclass
class Twist:
    # 线速度（米 / 秒）：x 前后（正 = 前进）、y 左右（正 = 左移）、z 未使用恒 0
    linear_x: float
    linear_y: float
    linear_z: float
    # 角速度（弧度 / 秒）：z 偏航（正 = 逆时针）、x / y 未使用恒 0
    angular_x: float
    angular_y: float
    angular_z: float
```

运动速度指令：linear_x 前进、linear_y 横移、angular_z 偏航，其余分量未使用恒 0；由局部速度循迹输出、实际运动执行消费。

## 2. 目标特征锁定

功能作用：依据文字描述在彩色图像中定位跟随目标，提取目标外观特征向量（REID），作为后续逐帧匹配的基准模板。任务开始时调用一次；换目标重新调用。锁定失败返回空值，换帧后可重试。

接口定义：

```python
lock_target_feature(color_image: ColorImage, desc: str) -> Optional[ReID]
```

输入：

| 字段 | 类型 | 业务作用 | 限制与边界 |
|---|---|---|---|
| color_image | ColorImage | 彩色图像 | 分辨率与环境参数 img_width 一致（现网 1280 × 720）；像素值 0 ~ 255 |
| desc | str | 跟随目标的文字描述，定位依据 | 非空字符串；空串或描述与画面无匹配返回 None |

输出：

| 字段 | 类型 | 业务作用 | 限制与边界 |
|---|---|---|---|
| 返回值 | Optional[ReID] | 目标外观特征向量（REID） | 1. 特征向量长度 = 512，由 model_dir 下 ReID 模型权重决定（现网 OSNet x1.0）；无参数可调，换模型权重才能换维度，构造期随模型加载一次确定<br>2. 锁定失败（描述与画面无匹配）返回 None，不抛异常<br>3. 成功的特征由调用方写入 REID 库（见 4） |

环境参数（track_params.yaml，2 ~ 5 接口共用）：

```yaml
# 必填：模型权重与推理引擎目录，目录缺失构造期报错
model_dir: /path/to/models
# TensorRT 推理开关，false 回退 PyTorch
use_trt: true
# 输入图缩放系数；推理前按本值缩放（0.5 = 1280×720 → 640×360），像素量降为 1/4，
# 降低检测 / 分割 / ReID 推理算力提升帧率；测角换算分子分母同用缩放后图宽，本值约掉不影响测角
scale_factor: 0.5
# ReID 余弦相似度命中阈值；降低易误跟，升高易丢目标
reid_threshold: 0.7
# REID 库容量上限（条）；实现构造期读取，库满淘汰最旧
reid_library_size: 20
# 相机水平视场角（度）；须与实配相机标定值一致，偏差直接引入测角系统误差
fov: 69.4
# 输入图宽（像素）；须与实际分辨率一致，否则像素偏角换算系统性偏差
img_width: 1280
# 卡尔曼过程噪声
kf_process_noise: 0.01
# 卡尔曼观测噪声
kf_measurement_noise: 1.0
# 丢失多少秒后从外推转冻结；防误冲保护窗口

lost_freeze_sec: 3.0
# 深度图与彩色图近似时间同步容差（秒）；传感层配对用，超差不配对
rgbd_sync_slop: 0.1
```

## 3. 目标特征匹配

功能作用：逐帧从彩色图像提取候选目标外观特征，与 REID 库比对，命中时输出当帧目标掩码（像素级命中区域）与当帧新提取的 REID 特征——掩码供目标位置定位接口测距，新特征供特征库更新接口维护模板；未命中返回 None，进入丢失处理流程。

接口定义：

```python
match_target_feature(color_image: ColorImage, reid_library: ReIDLibrary) -> Optional[Tuple[TargetMask, ReID]]
```

输入：

| 字段 | 类型 | 业务作用 | 限制与边界 |
|---|---|---|---|
| color_image | ColorImage | 当帧彩色图 | 分辨率与环境参数 img_width 一致（现网 1280 × 720）；像素值 0 ~ 255 |
| reid_library | ReIDLibrary | REID 库，匹配基准 | features 为空列表时必返回 None；命中阈值为环境参数 reid_threshold |

输出：

| 字段 | 类型 | 业务作用 | 限制与边界 |
|---|---|---|---|
| 返回值 | Optional[Tuple[TargetMask, ReID]] | 当帧目标命中区域（掩码）与当帧新外观特征（REID） | 1. 命中：返回（掩码, 特征）——掩码为框内局部掩码（结构定义见 1），特征供特征库更新接口消费<br>2. 未命中：返回 None |

环境参数：track_params.yaml，与 2 共用（本接口相关项：model_dir、use_trt、scale_factor、reid_threshold）。

## 4. 特征库更新

功能作用：将当帧新提取的 REID 特征并入特征库——库满淘汰最旧，适应目标外观渐变（光照、姿态变化）。空库（构造 `ReIDLibrary(features = [])`）的首条写入即建库，写入接口兼任初始化。库为原地更新，无返回值。

接口定义：

```python
update_feature_library(reid: ReID, reid_library: ReIDLibrary) -> None
```

输入：

| 字段 | 类型 | 业务作用 | 限制与边界 |
|---|---|---|---|
| reid | ReID | 当帧新特征（REID） | 来自特征匹配输出，未命中帧不调用本接口；特征长度与库内特征一致 |
| reid_library | ReIDLibrary | REID 库 | 原地更新，调用后即可用于后续匹配；容量上限由环境参数 reid_library_size 设定（现值 20），写满淘汰最旧 |

输出：无。

环境参数：track_params.yaml，与 2 共用（本接口相关项：reid_library_size）。

## 5. 目标位置定位

功能作用：持续输出目标世界坐标。当帧命中输出平滑位置（卡尔曼滤波融合当帧观测与历史状态，压制单帧观测噪声）；短暂遮挡输出外推位置；持续未命中超过设定丢失时长后坐标冻结（防误冲保护）。单帧异常保持上一拍输出、不中断流、不抛异常。

接口定义：

```python
locate_target(mask: Optional[TargetMask], depth_image: DepthImage, pose: RobotPose) -> MapPoint
```

输入：

| 字段 | 类型 | 业务作用 | 限制与边界 |
|---|---|---|---|
| mask | Optional[TargetMask] | 当帧目标掩码 | None 表示当帧未命中，走外推；非 None 时框（x、y、w、h）落在当帧深度图范围内（两图逐像素对齐，见 depth_image 行） |
| depth_image | DepthImage | 当帧深度图 | 毫米，0 = 无效；与产出掩码的彩色图像同帧配对且逐像素对齐（传感层保证：深度已重投影到彩色图像平面，近似时间同步，容差 rgbd_sync_slop 可配）；掩码框内深度全部无效视为本帧未命中 |
| pose | RobotPose | 机器人当前位姿 | position.x、position.y、yaw 均为有限数（非 NaN / 无穷）；与输出同坐标系 |

输出：

| 字段 | 类型 | 业务作用 | 限制与边界 |
|---|---|---|---|
| 返回值 | MapPoint | 目标世界坐标 | 1. z 不启用，恒为 0，与输入位姿同坐标系<br>2. 当帧命中输出平滑值，未命中输出外推值<br>3. 持续未命中超过设定丢失时长后坐标冻结 |

环境参数：track_params.yaml，与 2 共用（本接口相关项：fov、img_width、rgbd_sync_slop、kf_process_noise、kf_measurement_noise、lost_freeze_sec）。

## 6. 全局导航规划

功能作用：在栅格化地图上规划从当前位姿到目标位置的无碰撞路径，输出规划路径列表。成功保证：路径全程与障碍保持一定安全间隙，首点取起点所在格中心，末点为终点安全回撤后的落点；失败返回非 0 错误码 + 空路径，不抛异常，未预期异常转为错误码 6。同输入必同输出，跨调用无状态。

接口定义：

```python
plan_global_path(start_point: MapPoint, goal_point: MapPoint, grid_map: GridMap) -> GlobalPlanResult

@dataclass
class GlobalPlanResult:
    err_code: int           # 规划结果码，0 = 成功
    path: List[MapPoint]     # 规划路径列表，失败时空列表
```

输入：

| 字段 | 类型 | 业务作用 | 限制与边界 |
|---|---|---|---|
| start_point | MapPoint | 起点，取定位输出的当前位姿平面坐标 | 与 grid_map 同坐标系；z 不参与规划；落在地图覆盖范围外或周边无可通行格报错误码 4 |
| goal_point | MapPoint | 终点，业务目标位置 | 与 grid_map 同坐标系；z 不参与规划；不可达 / 覆盖范围外 / 位于障碍内分别报错误码 1 / 2 / 3 |
| grid_map | GridMap | 全局静态栅格地图 | 1. 结构定义见 1，调用方从 PCD 转换得到<br>2. 同一实例可跨多次调用复用，修改内容须重新构造<br>3. 字段违约束报错误码 5：resolution ≤ 0、单维格数超出 1 ~ 50000、width × height 超 2000 万、occupancy 长度不等于 width × height |

输出：


| 字段 | 类型 | 业务作用 | 限制与边界 |
|---|---|---|---|
| err_code | int | 规划结果码 | 0 = 成功<br>1 = 终点不可达（换目标或检查地图时效）<br>2 = 终点图外或落未知格<br>3 = 终点在障碍内且无法安全调整<br>4 = 起点非法（核对定位与地图一致性）<br>5 = 地图非法（字段违约束）<br>6 = 内部错误（保留现场反馈）<br>非 0 时 path 必为空 |
| path | List[MapPoint] | 规划路径列表 | 1. 成功时 ≥ 2 点、相邻点间距不超约 2 个格边长、全部点 z 不启用恒为 0、输出点为格中心坐标<br>2. 失败时空列表 |

调用规则：起终点、地图、输出路径三者必须同坐标系；使用 path 前先判 err_code == 0；不依赖 path 点数做业务判断（点数受平滑采样参数影响）。

职责边界：不读文件——PCD 点云到 GridMap 的转换（地面滤除、障碍高度判定、未知区标注）归调用方转换层；只保证拓扑正确，时间最优与运动学可行性归局部路径规划；性能参考：几百 × 几百格地图单次调用秒级内完成。

环境参数（planner_params.yaml）：

```yaml
# 障碍安全膨胀半径（米），路径与障碍保持的最小间隙
# > 0，建议 0.1~0.5；调大更安全但窄道可能报错误码 1，调小路径贴墙
inflation_radius: 0.2
# 平滑控制点取样间隔（格）
# ≥ 1，建议 3~20；调大路径更顺但拐角可能被削
downsample_step: 10
# 平滑段内取样步长，每段取样点数 = ceil(1/本值)
# (0, 1]，建议 0.1~0.5；只影响采样密度不影响形状
smooth_t_step: 0.3
# 终点位于障碍内时搜索替代落点的最小偏移（米）
# > 0，建议 0.2~1.0
goal_find_min_R: 0.5
# 终点安全回撤距离（米），实际停点离目标的距离由本值决定
# > 0，建议 0.2~1.0
goal_safety_margin: 0.5
# A* 搜索展开上限（节点数），防极端迷宫资源耗尽的保险丝
# > 0；字段名双下划线为历史原样保留
max__search_nodes: 300000
```

加载规则：yaml 缺失 / 损坏 / 语法错误或运行环境无解析库时，回退内置默认值（与上述默认值一致），打印一次告警，不报错不阻断；未定义键忽略并告警。构造期一次加载，修改须重启。

## 7. occmap 生成

功能作用：将实时点云按当前位姿落入局部栅格窗口，产出局部占据图（occmap），作为局部路径规划与局部速度循迹共用的统一障碍表达。窗口以当前位姿为中心、随机身移动；量程外与机身内部点剔除；空点云产出全未知图。同输入必同输出，无跨调用状态。

接口定义：

```python
build_occmap(cloud: PointCloud, pose: RobotPose) -> GridMap
```

输入：

| 字段 | 类型 | 业务作用 | 限制与边界 |
|---|---|---|---|
| cloud | PointCloud | 实时点云数据 | 与 pose 同坐标系；须已完成高度窗过滤（“什么算障碍”的定义归传感预处理）；点数可为 0（产出全未知图）；距位姿超出量程（过远 / 过近）或落在机身矩形内的点被剔除 |
| pose | RobotPose | 机器人当前位姿 | position.x、position.y、yaw 均为有限数（非 NaN / 无穷）；决定窗口中心与 origin |

输出：

| 字段 | 类型 | 业务作用 | 限制与边界 |
|---|---|---|---|
| 返回值 | GridMap | 局部滚动窗口栅格图（occmap） | 结构定义见 1；origin 随当拍位姿移动；无障碍区域为空闲，窗口外为未知 |

环境参数（occmap_params.yaml）：

```yaml
# 栅格分辨率（米 / 格）；> 0，建议 0.05~0.2，调小障碍表达更精细、耗时上升
resolution: 0.1
# 局部窗口边长（米）；> 0，建议 5~20，须覆盖局部规划与碰撞判定所需范围
window_size: 10.0
# 机身矩形 [长, 宽]（米），内部点剔除用；须与实配机型一致，剔除含边界
body_rect: [0.7, 0.35]
# 距离裁剪（米），窗口外 / 过近点剔除
range_clip: [0.1, 100]
# 降采样步长；≥ 1，调大点数减、栅格化耗时降
down_sample: 1
```

## 8. 局部路径规划

功能作用：以规划路径列表为引导、以其末端为目标，结合 occmap 输出局部避障轨迹。成功保证：轨迹全程与障碍保持安全距离（不小于机身内切圆半径 + 固定安全余量）。被障碍完全包围无法绕出时输出空轨迹。只消费实时 occmap，不使用全局地图。

接口定义：

```python
plan_local_path(ref_path: List[MapPoint], pose: RobotPose, occmap: GridMap) -> List[RobotPose]
```

输入：

| 字段 | 类型 | 业务作用 | 限制与边界 |
|---|---|---|---|
| ref_path | List[MapPoint] | 规划路径列表（参考路径），引导方向与目标来源 | 非空列表，空列表输出空轨迹；末端点即目标；与 occmap 同坐标系 |
| pose | RobotPose | 机器人当前位姿 | position.x、position.y、yaw 均为有限数，违反时输出空轨迹 |
| occmap | GridMap | 局部滚动窗口栅格图（occmap），障碍来源 | 来自 occmap 生成接口当拍输出；结构非法（分辨率、尺寸、数据长度不一致）输出空轨迹 |

输出：

| 字段 | 类型 | 业务作用 | 限制与边界 |
|---|---|---|---|
| 返回值 | List[RobotPose] | 局部避障轨迹 | 1. 空列表 = 规划失败<br>2. 成功时轨迹点数 = min(轨迹点数上限, max(6, 弹性带点数))，首点 = 当前位姿、末点贴合目标 |

环境参数（teb_params.yaml）：

```yaml
# 机身矩形 [长, 宽]（米），内切 / 外接圆半径计算用；须与实配机型一致
body_rect: [0.7, 0.35]
# 起点切线约束档位；NONE = 自然差分切线，SOFT = 软约束，STRICT = 硬约束
start_constraint: SOFT
# 安全距离（米），硬投影距离 = 内切圆半径 + 本值
# 调大离障更远但窄通道可通过性下降；最窄可通过净宽 ≈ 2 × (内切圆半径 + safety) + 机身横截面余量，
# 默认配置约 0.55 米量级
safety_distance: 0.1
# 输出轨迹点数上限；轨迹点数 = min(本值, max(6, n_pose))，默认配置恰 21 点
max_path_points: 300
# 兜底法向侧别偏好；false 左侧 / true 右侧

side_prefer_right: false
# A* 初始化开关；false 跳过 A* 直接直线初始化弹性带
use_astar_init: true
# A* 栅格分辨率（米）；调小路径更精细、耗时上升
astar_resolution: 0.11
# A* 膨胀余量（米）；参与膨胀第二档（四档降级首档为内切圆 + safety）
astar_inflation: 0.15
# A* 窗口边长（米）；窗口外障碍忽略
astar_window_len: 10.0
# 弹性带点数（含首末锚点）；必须 ≥ 3
n_pose: 21
# 弹性带主循环轮数上限
iterations: 80
# 梯度下降学习率
lr: 0.1
# 单轮单点位移上限（米）
max_step: 0.3
# 末端纯平滑轮数
final_smooth_iters: 40
# 平滑权重
w_smooth: 1.0
# 障碍推开权重
w_obstacle: 3.0
# 终点吸引权重
w_goal: 1.0
# 参考贴合权重
w_ref: 1.0
```

## 9. 局部速度循迹

功能作用：沿局部避障轨迹输出当前运动速度指令，保证轨迹贴合与运动平稳：前视距离随速度自适应；occmap 最近障碍距离分级降速；前视段转角大时降速；输出已限加速度、已三轴限幅。当拍最近障碍距离低于碰撞阈值立即输出零速。空轨迹、位姿非法时按加速度上限逐步降到零速，不抛异常。

接口定义：

```python
follow_local_path(traj: List[RobotPose], pose: RobotPose, occmap: GridMap, last_cmd: Twist) -> Twist
```

输入：

| 字段 | 类型 | 业务作用 | 限制与边界 |
|---|---|---|---|
| traj | List[RobotPose] | 局部避障轨迹 | 来自局部路径规划输出；空列表（规划失败）逐步降到零速 |
| pose | RobotPose | 机器人当前位姿 | 与 traj、occmap 同坐标系；前视点搜索与航向误差计算基准 |
| occmap | GridMap | 局部滚动窗口栅格图（occmap） | 来自 occmap 生成接口当拍输出；最近障碍距离来源（降速与碰撞判定） |
| last_cmd | Twist | 上一拍速度指令 | 输出速度相对本值限加速度；首拍传全零 Twist |

输出：

| 字段 | 类型 | 业务作用 | 限制与边界 |
|---|---|---|---|
| 返回值 | Twist | 当前运动速度指令 | 1. 平面分量 linear_x / linear_y / angular_z（米 / 秒、米 / 秒、弧度 / 秒）<br>2. 已限加速度、已三轴限幅<br>3. 障碍距离低于碰撞阈值时为零速 |

行为约束：目标丢失 / 轨迹供给停止时调用方停止供轨迹，本接口按空轨迹语义逐步降到零速；到达判定归调用方（判定到达后停止提供轨迹即可）；不感知控制周期（周期归调用方，dt 相关量由构造期参数固定）。

环境参数（follower_params.yaml）：

```yaml
# 前视距离下限（米）；前视距离随速度自适应（Ld = min + gain × 速度，钳位在两限之间）
lookahead_min: 0.3
# 前视距离上限（米）
lookahead_max: 0.8
# 前视距离随速度增益
lookahead_gain: 0.3
# 线速 P 增益
kp_v: 1.0
# 角速 P 增益
kp_w: 2.0
# 巡航速度（米 / 秒）
cruise_speed: 0.4
# 三轴限幅 [linear_x, linear_y, angular_z]（米 / 秒、米 / 秒、弧度 / 秒）
max_speed: [0.4, 0.2, 0.6]
# 限加速度（米 / 秒²），三轴同值；逐步降速与降到零速的加速度来源
max_acce: 0.4
# 障碍自适应降速第一档：位姿到最近障碍距离 < near_dist（米）时速度 × near_ratio
near_dist: 0.8
near_ratio: 0.75
# 障碍自适应降速第二档：距离 < urgent_dist（米）时速度 × urgent_ratio，与碰撞阈值衔接
urgent_dist: 0.5
urgent_ratio: 0.5
# 前视段转角降速：方向变化角 > turn_angle（弧度）时速度 × turn_ratio，与障碍降速联合作用
turn_angle: 0.5
turn_ratio: 0.6
# 碰撞距离阈值（米）；当拍最近障碍距离低于本值立即输出零速
collision_threshold: 0.15
# 降速下限（米 / 秒），各档降速后的速度下限
min_cruise: 0.05
```

## 10. 实际运动执行

功能作用：运动速度指令的消费端：对收到的指令做二次限幅后驱动底盘，指令供给中断由看门狗兜底（距最近一次指令超过设定超时输出零速）。不仲裁指令来源，对收到的指令一律执行——到达、避障等上游决策由上游以指令值或断流表达。

接口定义：

```python
execute_speed_cmd(cmd: Twist) -> None
```

输入：

| 字段 | 类型 | 业务作用 | 限制与边界 |
|---|---|---|---|
| cmd | Twist | 当拍运动速度指令 | 来自局部速度循迹输出；分量超出限幅阈值被二次限幅后执行，不拒绝 |

输出：无。

环境参数（drive_params.yaml）：

```yaml
# 消费端二次限幅 [linear_x, linear_y, angular_z]（米 / 秒、米 / 秒、弧度 / 秒）；防上游异常大指令直达底盘
clamp_limit: [1.5, 4.0, 3.0]
# 断流看门狗超时（秒）；指令供给中断超过本值输出零速
watchdog_timeout: 10
# 运动学模型；当前机型定死
kinematics: mecanum
```