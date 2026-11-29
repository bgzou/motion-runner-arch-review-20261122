# Collie MC 接口边界

> Stage 1 · 运控接口负责人评审稿 · 2026-11-29  
> 本文只定义 MC 的接口责任、对端义务和待签事项。不是系统总体接口设计，不是消息规格，不是实机安全批准。

## 0. 结论与范围

**MC 负责安全地执行一个获准动作或一组有效速度参考，并提供真实、可判断时效的运动状态；不负责业务任务仲裁、目标选择、导航规划或整机状态迁移。**

- 动作型任务：task_engine 经 `set_action/get_action` 与 MC 对接。
- 连续技能：follow/nav 及授权遥控器 RC 经 `set_input_source + locomotion/velocity` 与 MC 对接。
- 状态输出：`mc/common/state` 是 MC 唯一主动上行状态接口；查询应答不属于主动上行。
- 安全输入：MC 承接平台安全限制和整机门控事实，独立执行本地保护；全局 E_STOP 仅由 state_machine 拥有。
- 底层边界：只有 MC 的实时执行域向硬件抽象层（HAL）写正常运动命令，业务模块不直接写 HAL。硬件保护独立。

大脑只经 task_engine 的 `task/request` 提交任务；follow/nav 是 MC 的对端技能执行器，不是 MC 内部 Runner。RC 是授权速度源，不是 Task。不得增加第三业务指令面。

### 0.1 输入与依据

本轮重新读取现有 GitHub 仓库 `bgzou/motion-runner-arch-review-20261122` 的 `main` 分支，以下路径均实际读取成功。Blob SHA 用于锁定读取版本；链接为源文件，不是本文新增的接口。

| 代号 | 在线源文件 | Blob SHA | 本文采用范围 |
|---|---|---|---|
| P | [PROMPT_FOR_GPT_MC_INTERFACE_STAGE1.md](https://github.com/bgzou/motion-runner-arch-review-20261122/blob/main/interface-design/PROMPT_FOR_GPT_MC_INTERFACE_STAGE1.md) | `3153520886d19539871b4da2eecf8e226e478b22` | 本轮任务书、硬规则和通过标准 |
| V | [00_INTERFACE_SCOPE_AND_MATRIX_v3.md](https://github.com/bgzou/motion-runner-arch-review-20261122/blob/main/interface-design/00_INTERFACE_SCOPE_AND_MATRIX_v3.md) | `877d8b45bb321b0533507f7143e50363661e642e` | 系统上下文；§4–6、§8–9 接口、状态、冲突与未决项；446 行 |
| A | [APPENDIX_A_INTERNAL_API.md](https://github.com/bgzou/motion-runner-arch-review-20261122/blob/main/interface-design/APPENDIX_A_INTERNAL_API.md) | `1d04f94269167c2de6ea3b6ff414a6e65c3a5042` | §A.4–A.6 执行适配及内部算法排除项；259 行 |
| O | [MC_INTERFACE_OWNERSHIP_MATRIX.md](https://github.com/bgzou/motion-runner-arch-review-20261122/blob/main/interface-design/MC_INTERFACE_OWNERSHIP_MATRIX.md) | `d1d69e19265795eaa3635a6f0f22f8eb3e5593b1` | MC 所有权、对端责任、内部保护；57 行 |
| R | [REVIEW_INTERFACE_STAGE1_V3.md](https://github.com/bgzou/motion-runner-arch-review-20261122/blob/main/interface-design/REVIEW_INTERFACE_STAGE1_V3.md) | `5847f2b35eca261169bc838d3873c084125f8d01` | §3–4、§6 范围修正及上机限制；138 行 |
| N | [input/follow_nav_interface_v1.0.md](https://github.com/bgzou/motion-runner-arch-review-20261122/blob/main/interface-design/input/follow_nav_interface_v1.0.md) | `15eb5483106e7ebef6d086ba2c38d660b39af1a4` | 实际读取 23,649 bytes / 501 行；§1、§9–10 为内部算法边界参考 |

V 中的 I01–I29、IF-TS、IF-SEC 均沿用原编号。V 是系统上下文，不是 MC 合同；本文不重新裁决其他领域。N 的算法行为属于参考，不升级为产品接口。

本文的“MC 保证”指**拟签的责任与验收目标**，不表示已完成代码、联调或实机验证。`TBD` 表示待裁决；§4 登记其 owner 与最晚确认阶段。Stage 2 指后续 MC 消息目录及状态/失败合同阶段；本轮不生成这些交付物。

## 1. MC 自有接口清单

### 1.1 对外业务接口：两个指令面

下表仅规定用途、责任与边界。接口统一沿用 `/robot/mc/` 前缀，列出的六个名字包括两个写入入口族、两个查询和一个速度话题、一个状态话题；它们**不是六个独立控制面**。所有权为 MC-owned；协议涉及的平台和对端约束仍须联合签发。

| v3 索引 / 接口 | 用途 | 生产者或调用方 → 消费者或服务方 | MC 保证（设计合同） | 失败边界 | 频率 / 时效 |
|---|---|---|---|---|---|
| I08 / IF-TS-15 `set_action` | A 面：请求单一目标动作，如 `quad_stand`、姿态变形、表演 | task_engine → MC；MC 返回受理结果 | 核对授权、动作可用性及当前运动/安全条件；MC 拥有动作迁移与执行事实；受理不等于完成；支持已约定的取消语义与安全退出；不要求调用方先取得连续速度租约 | 未获准、动作不可用、非法切换、超时或执行故障不得误报成功；不得为完成业务任务绕过本地保护 | 事件级；受理时限、限频、取消/退出时限 TBD-02 |
| I09 / IF-TS-15 `get_action` | A 面：按需查询动作执行事实 | task_engine → MC；MC 返回查询结果 | 返回 MC 权威动作事实及切换就绪信息；查询不触发动作、不授予控制权 | 查询超时或状态不可确认视为未知；不因查询失败盲目重发动作 | 按需；查询频率和时效 TBD-02、TBD-08 |
| I10 / IF-TS-11 `set_input_source` | B 面：申请、释放及既有查询语义；管理连续速度控制权 | follow、nav、授权 RC → MC；MC 返回仲裁结果 | 核验调用授权；同一运动资源只允许一个有效持权源；未实际获权的参考不得生效；抢占须先撤旧权并确认安全交接；授权有时效 | 无权、冲突、条件不满足时拒绝或按已签规则等待；过期、撤权后旧参考不得继续生效 | 申请/释放为事件级；租期、续租及申请应答时限 TBD-05、TBD-06 |
| I22 `get_current_input_source` | B 面：只读查询当前控制权 | 获准系统调用方（非大脑）→ MC；MC 返回查询结果 | 提供 MC 仲裁事实；查询成功不代表查询者获权；保留独立接口名还是并入 I10 查询语义 TBD | 查询失败不推定持权或无持权；不凭查询缓存越权发速度 | 按需；独立服务绑定、频率及查询新鲜度 TBD-08 |
| I11/I12/I13 `locomotion/velocity` | B 面：连续机体速度参考；三个来源共用同一合同 | 当前持权 follow、nav 或授权 RC → MC | 检查来源授权、参考顺序、时效、坐标/运动形态适用性、数值有效性和安全限制；无效参考不产生正常运动；MC 决定保护性响应 | 非持权、过期、重复/乱序、非法数值或不适用参考不得覆盖有效新参考；断流、撤权或安全许可失效后不能无限沿用旧非零速度；零速参考不是已停稳证明 | follow/nav ≥10 Hz 为对标基线，非已签最低值；RC 频率、样本 TTL、断流时限、坐标及范围 TBD-04～06 |
| I14 `mc/common/state` | MC 唯一主动上行：`McCommonState` | MC → task_engine、安全模块；HMI/follow/nav 直订待签 | MC 发布动作执行、实际运动、形态、控制权和本地保护事实；提供判断状态新鲜度所需语义；不发布第二份 TaskState、FollowState、NaviState、SystemState | 未知、不可确认或陈旧状态不得伪报已完成/已停稳；接收方负责识别断流，不能在 MC 完全失联时依赖它继续发故障状态 | 50 Hz + 同一话题变化事件为 V 设计基线；接收端超时、订阅授权与停止确认路径 TBD-08 |

依据：V §4/§5（I08–I14、I22）、O 自有接口条目、R §4。`set_action/get_action` 与 `set_input_source + locomotion/velocity` 分别属于 A/B 面；只读查询不构成业务指令面。

**典型分流判定：** `quad_stand` 是动作目标；follow/nav 是持续产生速度的技能。若导航任务需要先变形，由 task_engine 另行向 MC 发起动作步骤，确认 MC 形态与执行条件后，再由技能申请速度控制权。follow/nav 不直接通过动作面指定 MC 的中间动作，也不通过速度面编码变形。两面不混不等于允许二者同时控制同一运动资源。

### 1.2 MC 承接的安全输入（平台拥有协议，非 MC-owned 接口）

这一组接口属于 platform-owned，列在此处是因为 MC 有接收与执行责任，**不是将其重新归为 MC 自有接口**。安全约束不产生常规业务速度或动作目标，不计为第三业务指令面。

| v3 索引 / 输入 | 生产者 → 消费者 | MC 承接责任 | 失败边界 | 频率 / 时效 |
|---|---|---|---|---|
| I18 / IF-SEC-06 `/robot/mc/set_safety_limit` | 平台 Safety → MC | 接收可信运动限制，遵守已签的限速和动作限制；在现有运动约束与本地保护范围内执行；拒绝越权或非法请求 | 失败不自动放宽已有安全限制；必要时升级本地保护；不自行解除全局 E_STOP | 限制变化事件；生效确认、失联时效 TBD-07 |
| I19 / IF-TS-05 `/robot/system/state` | state_machine → MC 等 | 消费整机状态和门控事实；非就绪或未知时不新增运动授权；不发布第二份整机状态 | 系统态陈旧或失联进入已签保守策略；不等待普通状态心跳才执行本地保护 | 1 Hz 级 + 迁移事件为 V 基线；新鲜度和快速保护路径 TBD-07 |
| 软件急停的及时保护输入（现有安全体系内，物理绑定 TBD） | 平台 Safety / state_machine → MC | 接收可信保护事实后执行本地保护，不等待任务结算；硬件急停独立于普通业务链 | 业务请求、域状态或任务取消失败不能阻断急停；解除不自动恢复旧任务 | 事件级；传输路径、反应时间和恢复条件 TBD-07 |

`trigger_estop`、`release_estop`、`system/migrate`、`safety/status` 等平台接口的内部协议由相应平台 owner 负责。本文不新增一个 MC 急停 RPC，也不把低频 `system/state` 心跳当作唯一实时急停链。MC 需要的 SafetyStatus 事实及消费路径同属 TBD-07。

### 1.3 MC 内部责任（不暴露为产品接口）

| 内部边界 | 用途 / MC 保证（设计合同） | 内部生产者 → 消费者 | 失败边界 | 频率 / 时效依据 |
|---|---|---|---|---|
| 输入源仲裁与 ControlLease | 运动资源独占；控制权申请、有效期、撤销与交接；不把任务授权等同运动权 | MC 仲裁域 → MC 运动执行域 | 租权丢失后停止接受旧源运动参考；安全交接未确认时不放行冲突运动 | 产品源静默窗口 1000 ms 为讨论基线；V1.3 内部资源租约初值 500 ms、续租 ≤150 ms；二者关系、最终值及样本 TTL TBD-05 |
| SafetyLease 与本地保护 | 正常运动须有有效本地安全许可；不能凭业务授权越过安全约束 | MC 本地安全域 → MC 运动执行域 | 安全许可失效、运动候选失效等触发本地保护；不自行改写 SystemState | 本地安全核 100 Hz、SafetyLease 30 ms 为已有设计基线；不是速度参考 TTL，也不是已实测安全承诺 |
| 唯一 HAL writer | MC 实时执行域是正常关节命令唯一出口；HAL 有独立拒收和设备看门狗责任 | MC RT → HAL；设备反馈返回 MC | 非法或失效命令不能维持正常输出；MC 不能代替 HAL 保证设备已执行；硬件保护不被业务阻塞 | 策略/Worker 50 Hz、RT 200 Hz、HAL/PD 1 kHz；RT 默认零阶保持（ZOH）；HAL watchdog 15 ms 为现有合同基线，未签收 |

依据：V §4.1/§10、A §A.5.3/§A.6、O 内部责任及 R 的上机限制。内部机制不是新增 RPC 或 Topic；这里不定义线程、数据结构、控制算法或设备协议。HAL 是边界对端而非 MC 代其承诺的硬件实现。

**四类时效不能合并：** 产品输入源静默租期、MC 内部 ControlLease、单条速度样本有效期（TTL）以及本地安全/设备保护期限分别约束不同失效。V 的 1000 ms 与 500/150 ms 尚未形成联合签发的统一合同；O 要求区分外部源租期与内部资源租约。本文保留两层口径和待签状态，不指定换算关系。内部候选 25 ms 有效/保持基线也不能直接作为外部速度 TTL。N 的 10 s 看门狗不用于产品 MC。

## 2. 对端义务清单

下表定义 MC 需要的交接条件，不定义对端内部实现。`待签` 列指双方确认事项，不表示 MC 对对端拥有最终裁决权。

| 对端 | MC 需要对方提供 | 对方需要 MC 提供 | 待签 |
|---|---|---|---|
| task_engine（平台） | 已仲裁的单一动作请求；任务关联和授权凭据（`task_id/token` 的角色需确认）；动作/连续技能分流结果；已授权取消意图及执行相关性；对端任务状态映射 | 动作受理/拒绝、当前执行与切换就绪、取消后的实际退出事实；MC 权威状态及失权事实，供任务聚合使用 | TBD-01～03、TBD-06、TBD-08；任务仲裁、标识分配、TaskState 迁移、取消入口由平台负责 |
| follow（小脑） | 合法 source、申请的优先级和授权条件；符合规范的连续速度、频率、坐标和参考点；目标丢失/到达/失败时停止正常运动参考并结束或交接控制权；不能把冻结目标位置当作继续运动许可 | 输入源授予/拒绝/失权事实；速度接纳和本地保护边界；可用于确认安全退出的 MC 运动事实（获取路径待签） | TBD-03～06、TBD-08～09；FollowState 及丢失/重捕策略由 follow 负责 |
| nav（小脑） | 合法 source、申请优先级、频率、坐标与参考点；定位可信且速度参考有效；不可达、定位失效、到达或失败时停止正常运动参考并退出或交接 | 输入源授予/拒绝/失权事实；允许的运动形态、速度约束及实际运动/退出事实（获取路径待签） | TBD-03～06、TBD-08～09；NaviState、目标与规划由 nav 负责 |
| brain（大脑） | 只通过 `task/request` 提交任务，其他任务确认/控制由平台规定；不直接给 MC 发动作、申请输入源或发速度 | 经 task_engine 聚合的业务结果；不要求 MC 新建面向大脑的命令或状态接口 | TBD-01～02、TBD-08；信息展示由平台对接，不由 MC 直接向大脑开放控制 |
| state_machine / Safety（平台） | SystemState/E_STOP 权威事实、安全限制、及时保护输入、权限和解除条件；全局状态的有效期与失联规则 | 本地保护与实际运动事实；执行安全限制的受理或失败结果；明确的 MC 本地保护边界 | TBD-06～07；全局 E_STOP 迁移、解除及安全政策由平台所有 |
| RC（授权遥控器/手柄） | 合法来源与优先级、速度参考频率、坐标、松手/断连处理及授权信息；实时控制不创建 Task | 控制权裁决、抢占与退出事实；与其他速度源一致的时效和安全约束 | TBD-04～06；特定姿态权限未定，不据此开放 RC 直调动作或 HAL |
| HMI（人机界面） | 所需运动事实、订阅对象与平台授权、可接受更新频率及陈旧展示规则 | 现有 `mc/common/state` 只读状态能力；不为显示层新增主动 MC 状态源 | TBD-08；V1.3 有 HMI 设计对象依据，但直订权限未签 |

依据：O 对端问题清单、R §3–4、V §5 I14 订阅复核及 §8.3 失败责任。follow/nav 直订 `mc/common/state` 不是既定产品合同；MC 提供可核验的运动事实，双方须签发实际获取路径。MC 不接管对端任务或技能的状态机。

## 3. 四类所有权矩阵

### 3.1 分类口径

| 类别 | 定义 | MC 在评审中的角色 |
|---|---|---|
| MC-owned | MC 自有运动接口或内部运动保护责任 | 定义/提议 MC 行为合同；与调用方确认共享语义 |
| peer-owned | 大脑、小脑技能、定位/感知、RC、HMI 各自的领域能力和状态 | 提出交接需要；不决定对端内部语义 |
| platform-owned | task_engine、state_machine、平台 Safety 的协议及治理责任 | 消费/承接或引用；平台 owner 最终维护其协议 |
| reference-only | N 内部算法 API、附录 A 中的算法与原配置 | 用于核对适配边界；不纳入产品 MC 外部合同 |

分类以**合同所有权**为准，而非路径名称、谁发消息或谁负责服务实现。每个条目只归一个类别；协作方不等于第二个 owner。

### 3.2 与 v3 的对应关系

下表覆盖 V 的 29 个接口索引（同一接口的多个逻辑绑定或来源合并登记），用于说明哪些留在 MC 主合同，哪些退出主合同；不重抄系统接口矩阵。

| v3 索引 / 对象 | 所有权类别 | 合同 owner | 本文处理 |
|---|---|---|---|
| I08 `mc/set_action`、I09 `mc/get_action` | MC-owned | MC | 保留 A 面 |
| I10 `mc/set_input_source`、I22 `mc/get_current_input_source` | MC-owned | MC（承接协议须对齐 IF-TS-11） | 保留 B 面；I22 独立物理绑定 TBD-08 |
| I11–I13 `mc/locomotion/velocity` | MC-owned | MC | 一个速度合同，多个获准来源，不拆成三个接口 |
| I14 `mc/common/state` / McCommonState | MC-owned | MC | 保留唯一主动状态出口 |
| I01 `task/request`、I02 `task/control`、I23 `task/cancel` | platform-owned | task_engine | 任务入口与取消事务归平台；I02/I23 不由 MC 决定物理兼容 |
| I03 `task/state` / TaskState | platform-owned | task_engine | 对端任务事实，MC 不定义枚举/迁移 |
| I04/I05 `task/executor/ctl`（IF-TS-14 逻辑端点） | platform-owned | task_engine 所属 TS 域维护逻辑协议 | 仅引用逻辑契约；物理承接由平台与 follow/nav 确认，不由 MC 选择。V 的 follow/nav 行 owner 表示执行承接方，本文按逻辑协议归类 |
| I06 `follow/state` / FollowState | peer-owned | follow | 域状态由 follow 发布，MC 不定义 |
| I07 `navi/state` / NaviState | peer-owned | nav | 域状态由 nav 发布，MC 不定义 |
| I24 `follow/task_ctrl`、I25 `follow/set_follow_task_biped` | peer-owned | follow | 域绑定/配置候选；不成为 MC 业务入口 |
| I26 `navi/set_task`、I27 `navi/load_map` | peer-owned | nav | 域绑定/地图配置候选；不成为 MC 业务入口 |
| I28 `perception/follow_candidates` | peer-owned | 跟随感知 | 技能输入，退出 MC 主合同 |
| I29 `odom/status` | peer-owned | 定位模块 | 定位可信度事实；对端门控，退出 MC 主合同 |
| I15 `safety/trigger_estop`、I16 `safety/release_estop`、I17 `safety/status`、I21 `safety/query` | platform-owned | 平台 Safety | 平台安全入口、事实和准入；MC 不定义平台安全协议 |
| I18 `mc/set_safety_limit` | platform-owned | 平台 Safety（IF-SEC-06 协议） | MC 承接安全限制，详见 §1.2；路径在 MC 下不改变归属 |
| I19 `system/state` / SystemState、I20 `system/migrate` | platform-owned | state_machine | MC 消费整机事实；全局 E_STOP 唯一 owner 为 state_machine |
| 输入源仲裁、ControlLease、SafetyLease、MC 本地保护、唯一正常 HAL writer | MC-owned | MC | 域内责任；不增加产品接口 |
| 大脑任务规划、RC 遥控意图与输入处理、HMI 展示 | peer-owned | 各自领域 | 不纳入 MC 主合同；RC 运动输入仍必须使用 MC-owned 速度合同 |
| 平台订阅授权及软件急停协同协议 | platform-owned | 平台相应 owner | MC 提出对接约束；物理绑定待签 |
| N 中 ReID、GridMap、Twist、planner/follower、`follow_local_path` | reference-only | 小脑算法域（原始资料维护方） | 仅参考附录 A；不把内部函数列为系统端点 |
| N 中 `execute_speed_cmd`、10 s 看门狗、mecanum 配置 | reference-only | 小脑算法域（原始资料维护方） | 只用于隔离仿真/台架参考；明确排除产品底盘/HAL 直接调用 |

I04/I05 的**逻辑协议**归平台，与 I24/I26 的域物理绑定候选不是重复所有权。若最终采用域服务作为 IF-TS-14 的唯一物理入口，由平台与技能 owner 在其文档中确认，本文不裁决。I18 保留 V 的 Safety 协议 owner，MC 的执行责任不另列一个重复所有权条目。

### 3.3 状态责任边界（仅归属，不定义状态机）

| 状态 | 唯一 owner | MC 的关系 |
|---|---|---|
| TaskState | task_engine | 提供执行事实供平台映射；不维护业务任务生命周期 |
| FollowState | follow | 对端域状态，可用于协同或观测；不规定枚举，不作为 MC 运动真值 |
| NaviState | nav | 对端域状态，可用于协同或观测；到达不等于本体已停稳 |
| McCommonState | MC | 发布 MC 自有运动事实；唯一主动状态输出 |
| SystemState（含全局 E_STOP） | state_machine | 消费门控事实；本地保护不生成第二份全局状态 |
| SafetyStatus（补充） | 平台 Safety | 安全事实；不等同全局 E_STOP，消费边界待签 |

MC 不需要拥有或完整订阅前三种业务/技能状态才能执行一个合法运动参考。哪些对端事实必须传入 MC 由联合接口确定；业务终态由 task_engine 依据域状态及 MC 事实结算。动作受理、域到达、零速请求和物理停稳是不同事实。

## 4. 不写死清单（联合裁决事项）

TBD 统一编号，后文会议问题按此追踪。所谓“最晚阶段”是交付闸门，不是日历日期；不代表其数值已经通过测试。涉及外部字段语义的事项在 Stage 2 规格冻结前确定；涉及实测性能或安全的事项还需在后续联调/HIL 与实机签发前验证。HIL 指硬件在环测试。

| 编号 | TBD 事项 | 为什么 MC 不能单方面决定 | owner / 需找谁谈 | 最晚确认阶段 |
|---|---|---|---|---|
| TBD-01 | TaskState / FollowState / NaviState 枚举、迁移、状态映射与任务仲裁 | 属业务及技能语义；MC 只提供运动事实，不能决定用户任务何时完成 | task_engine、follow、nav 各自拥有本域状态；task_engine 负责任务聚合，MC 确认所需事实 | Stage 2 前明确映射责任与 MC 事实需求；对端内部状态机由其自行签发，不列为 MC 设计交付 |
| TBD-02 | `task_id/token` 权威、取消关联、I02/I23 取消入口、动作受理/完成/取消与查询时限 | 任务归属与生命周期由平台定义；MC 只负责动作执行与安全退出；V 的 I02 主入口/I23 兼容仅为平台待确认建议 | task_engine（任务入口与标识）、MC（动作退出事实）、平台 Safety | Stage 2 规格冻结前；取消时限的实测在联调/HIL 前验证 |
| TBD-03 | IF-TS-14 物理主入口选 `executor/ctl` 或 `follow/task_ctrl` / `navi/set_task`；域配置绑定及任务分流 | 不属于 MC 运动执行入口；两套绑定不可各自独立启动同一技能，但选择权在对端 | task_engine + follow/nav；MC 仅确认最终仍走 A/B 两面 | Stage 2 前确认交接责任与对接路径；详细对端接口由其自行维护 |
| TBD-04 | 速度坐标系、参考点、单位、四足/双足合法方向、形态切换期间速度有效条件 | 必须与导航/跟随/RC、定位和机器人描述及运动形态一致；不能把 N 的平面定义直接当产品签发值 | MC + follow/nav + RC + 定位/机器人描述 owner | Stage 2 速度合同冻结前 |
| TBD-05 | 产品静默租期 1000 ms 与 V1.3 内部 ControlLease 500 ms / 续租 ≤150 ms 的关系；速度发布频率、样本 TTL、失联与撤权时限 | 外部发送周期、链路时延和可停条件由多方共同决定；三类期限不等价。≥10 Hz 为对标，10 s 不进入产品合同 | MC（仲裁/保护）、follow/nav/RC（发送约束）、平台 Safety（风险条件） | Stage 2 时效语义及参数基线冻结前；最终安全值须经后续测试签发 |
| TBD-06 | source 名称、优先级、授权范围、RC 抢占后 pause/cancel、RC 特定姿态权限 | MC 拥有运动权仲裁，平台拥有业务权限和任务结算；RC 不建 Task 不代表拥有任意动作权限 | MC + task_engine + RC + follow/nav + Safety | Stage 2 权限及抢占合同冻结前 |
| TBD-07 | 安全输入、软件急停及时保护通道、SystemState/SafetyStatus 新鲜度、失联策略、解除与恢复条件 | 全局 E_STOP 属 state_machine；MC 不定义平台政策；低频状态心跳不能代替及时保护 | Safety + state_machine + MC + HAL 责任方 | Stage 2 安全输入边界冻结前；端到端反应时间和解除条件须在安全联调/HIL 签发 |
| TBD-08 | follow/nav/HMI 是否直订 `mc/common/state`、查询绑定、订阅权限、频次、陈旧判定及控制权/停止确认路径 | V 有 task_engine/Safety 订阅依据，HMI 是设计对象，follow/nav 直订缺明确产品依据；授权和实际消费路径由多方确定 | MC（发布及查询语义）、平台（授权）、follow/nav、HMI、task_engine | Stage 2 状态与查询合同冻结前 |
| TBD-09 | 目标丢失、到达、定位不可信或导航失败时技能退出与 MC 停止确认的交接 | 技能知道目标/定位是否有效；MC 知道参考是否有效及运动保护事实。业务终态不能由 MC 猜测 | follow/nav + 定位 + task_engine + MC | Stage 2 失败责任及终态交接合同冻结前 |

以上对应 V §9 OP-01–08，按 MC 负责人视角拆分；不替对端签发新规则。N 原文与附录已读取，不再列为输入缺失；但算法团队确认适配仍属 TBD-04/05/09。P0、WCET 和 HIL 是另行保留的质量与上机闸门，不借 TBD 关闭。

## 5. MC 边界图

只画 MC 对接关系。灰盒代表外部领域，不展开任务、跟随、导航状态机。粗边框为 MC；虚线为状态订阅候选或独立保护关系，不代表已签物理链路。

```mermaid
flowchart TB
    B["大脑：Agent"] -->|"task/request"| T["平台：task_engine"]
    T -->|"技能生命周期：对端契约待签"| F["小脑：follow / nav"]
    RC["授权 RC：非 Task"]
    PS["平台：Safety / state_machine"]
    HMI["HMI：只读"]
    subgraph MC["MC 运控边界"]
        direction TB
        A1["A 动作面<br/>set_action / get_action"]
        B1["B 连续速度面<br/>set_input_source / 查询 / velocity"]
        SI["安全输入承接<br/>非业务指令面"]
        E["运动执行与本地保护<br/>唯一正常 HAL writer"]
        ST["McCommonState<br/>唯一主动上行"]
        A1 --> E
        B1 --> E
        SI --> E
        E --> ST
    end
    T -->|"获准动作请求 / 查询"| A1
    F -->|"申请控制权 + 持权速度"| B1
    RC -->|"同一连续速度合同"| B1
    PS -->|"安全限制 / 整机门控事实"| SI
    ST -->|"mc/common/state"| T
    ST -->|"mc/common/state"| PS
    ST -.->|"可选直订 TBD-08"| F
    ST -.->|"可选直订 TBD-08"| HMI
    E -->|"唯一正常运动命令"| HAL["HAL / 设备"]
    HAL -->|"反馈 / 拒收事实"| E
    HW["独立硬件保护"] -.-> HAL
    classDef peer fill:#f1f3f5,stroke:#9aa0a6,color:#30343b;
    classDef motion fill:#eaf3ff,stroke:#3569a8,color:#183c65;
    classDef safety fill:#fff2e9,stroke:#b86c32,color:#703c1a;
    classDef state fill:#e9f5ee,stroke:#488963,color:#235139;
    class B,T,F,RC,PS,HMI,HAL,HW peer;
    class A1,B1,E motion;
    class SI safety;
    class ST state;
    style MC fill:#ffffff,stroke:#3569a8,stroke-width:2px
```

图中大脑无任何直达 MC 的边。MC 唯一主动上行是 ST，查询/受理返回沿原服务关系完成。Safety/state_machine 合并为一个灰盒仅为简图，二者 owner 不合并。软件急停的快速保护输入尚待平台与 MC 确认，不能从图中的普通整机状态边推出具体急停传输实现。

**内部算法适配边界（A §A.4，N §9–10）：**

`follow_local_path` → `Twist` → `VelocityPublisherAdapter` → `/robot/mc/locomotion/velocity`。

`VelocityPublisherAdapter` 仅指对端将内部数学量转换为产品速度参考的逻辑职责，须遵循已获控制权和来源、顺序、时间、坐标、有效期、档位等语义，不在本文设计其类或字段。N L108–121 的 Twist 本身不能证明控制权和时效；N L413–438 的局部循迹输出零速也不证明真实停止。N L474–490 的 `execute_speed_cmd` 不仲裁来源、直接驱动底盘；L497–500 的 10 s 看门狗及 mecanum 配置只作原文参考。**该执行函数只允许隔离仿真/台架内部使用，禁止接入产品底盘或产品 HAL。**

## 6. 对端会议问题（8 项）

每个问题的预期输出是双方确认的责任或边界，不是要求 MC 代替对端编写详细协议。

| 编号 | 找谁 | 会议上直接问什么 | 期望得到的确认 | 关联 |
|---|---|---|---|---|
| Q1 | task_engine | 谁生成和校验任务关联与授权凭据？动作和连续技能怎么分流？MC 返回哪些事实后，平台才能结算任务？ | 平台负责任务仲裁与映射；MC 只提供动作/运动/控制权事实 | TBD-01/02/03 |
| Q2 | task_engine + follow/nav | 取消到底通过哪个平台主入口？IF-TS-14 采用哪个物理绑定？取消、到达或失败后，如何确认 MC 退出并避免重复启动？ | 每种生命周期操作只有一个主合同；明确取消责任、退出确认及时限 | TBD-02/03/09 |
| Q3 | follow/nav + 定位 | 给 MC 的速度相对哪个坐标系、哪个参考点？双足和四足的正方向与允许分量是否一致？目标丢失、不可达或定位失效后如何停止正常参考？ | 一致的速度物理语义和技能退出责任，不冻结对端状态机 | TBD-04/09 |
| Q4 | follow/nav + RC + MC + Safety | 速度多久发一次、多久算旧样本、多久失去源控制权？1000 ms 外部租期与 500/150 ms 内部租约如何对齐？ | 分开的时效基线和验证责任，不把 N 的 10 s 当产品保护值 | TBD-05/06 |
| Q5 | brain | 是否确认新任务只经 task/request？动作执行事实和业务结果是否由平台提供，而不要求直接控制 MC？ | 大脑与 MC 无直连；任务回执及展示需求交由平台 | TBD-01/02/08 |
| Q6 | Safety + state_machine | 谁发布全局 E_STOP 和解除事实？软件急停如何及时到达 MC？状态失联时 MC 消费什么事实、执行何种保护约束？ | 权威、快速保护链、恢复及反应时间的责任边界 | TBD-07 |
| Q7 | RC + task_engine + Safety | RC 授权与优先级谁批准？抢占后由谁决定原技能暂停或取消？是否确有特定姿态权限需求？ | RC 非 Task，单源交接；特殊姿态权限不默认开放 | TBD-06 |
| Q8 | HMI + follow/nav + 平台 | 谁确实需要直订 mc/common/state？如果不直订，控制权/停止确认从现有哪条路径获得？状态陈旧时如何处理？ | 只读订阅白名单、更新频率与新鲜度责任；不新增第二个主动状态出口 | TBD-08 |

## 7. 非目标与评审闸门

- 不定义 proto/msg/srv 字段、枚举、错误码、QoS、序列化或代码；不写 Runner、HAL、规划、控制、适配器或安全实现。
- 不替大脑、小脑、平台决定任务分类内部规则、TaskState/FollowState/NaviState 迁移、任务仲裁、平台取消入口、IF-TS-14 物理服务或全局 E_STOP 逻辑。
- 不把 N 或附录 A 升格为 MC 外部合同；不新增第三业务指令面；不复制 V 的完整系统设计。
- 不修改 V、附录 A、所有权矩阵、V1.3 架构或其他仓库文件。本文仅交付边界评审稿。
- 不宣称 P0 `can_exit` 已修、50 Hz 最坏执行时间（WCET）已实测、ZOH/HAL watchdog/HIL 已签收或双足/Q2B（四足转双足）资产已批准。50/200/1000 Hz 等保持既有设计基线，不等于实机验证结果。**不能据本文批准上机。**

| 任务书通过标准 | 本文自查 |
|---|---|
| 每个接口唯一所有权类别 | §3 覆盖 V 的全部 I01–I29，按合同 owner 分类；I18 与 IF-TS-14 的承接责任单独解释 |
| MC 只承诺自身责任 | §1 保留六个接口名字及内部责任；安全输入归平台协议，MC 只承接 |
| 未定项有 owner 和阶段 | §4 九项 TBD，§6 八个会议问题覆盖所有指定对端 |
| 两指令面不混、大脑不直连 | §0、§1、§5 |
| TaskState/FollowState/NaviState 不属于 MC 合同 | §2、§3.3 |
| 唯一主动上行、唯一正常 HAL writer、全局 E_STOP 单一 owner | §1、§3、§5 |
| execute_speed_cmd 不进入产品 | §3.2、§5；N 原文证据已核对 |
| 不提前进入详细接口设计 | 本次只交本文件，待负责人确认后再启动后续 MC 合同阶段 |

**评审结论：** 本稿可作为 MC 接口边界讨论材料，待用户确认及相关 owner 联合裁决。未完成的 TBD 不视为已签；不生成 `01_MC_MESSAGE_CATALOG.md` 或 `02_MC_STATE_AND_FAILURE.md`。
