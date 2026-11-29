# Collie MC ↔ 大脑 / 小脑导航 / 跟随：接口范围与矩阵

> Stage 1 · 2026-11-29 · 联合评审稿（完整任务书复核版）（非实机批准）

## 0. 设计结论

大脑只经 `/robot/task/request` 向 task_engine 提交任务，不直连 MC。动作型任务通过 `set_action/get_action`，连续技能通过 `set_input_source + locomotion/velocity`。follow/nav 是小脑域执行器，不是 MC Runner。RC 为授权遥控器或手柄，不创建 Task。MC 唯一主动上行状态为 `mc/common/state`；全局 E_STOP 唯一权威为 state_machine。安全限制与只读查询不是第三业务指令面。

本文以系统架构第 3/5/12 章为系统接口依据，MC V1.3 为域内设计及时序依据。本次硬规则用于解决跨文档冲突；不宣称原文档已修改。上一轮 GitHub main 已读取，创建本文件时返回 HTTP 403 Resource not accessible by integration，未提交任何修改。本轮按完整任务书仅复核和更新本文件，不再次写入仓库。

## 1. 输入读取记录

| 代号 | 输入 | 分类 | 读取与使用记录 |
|---|---|---|---|
| A | architecture/architecture-design.md | 外部接口；T1 对标为证据 | 已读取，blob `26f7994205b92a928198388388e609bbd65a0d87`；§3.6.4/3.6.5、§3.8.1，命名、服务、话题、场景链路 |
| T | architecture/task-engine-and-state-machine.md | 外部接口权威 | 已读取，blob `6bc45c036184fd107f6814c64e48d62d919e91ad`；§5.6.2/5.7，IF-TS-01/03/11/14/15 及取消、整机状态 |
| S | architecture/security-module-architecture.md | 外部接口权威 | 已读取，blob `265f46a5a5516dfb1bc686de10613219b16be9ff`；§12.7，IF-SEC-01/02/03/06 及复用 IF-TS-06 |
| M | v1.3/merged/Collie_MC_V1.3_Full_D0-D16_50Hz.md | MC 域内设计背景及约束 | 已读取，blob `8e4d90178955d5a6b425ec6417cc8374f2b42ecd`；D4.4–D4.6、D6.1–D6.3、D7；四 RPC、双流、控制权与保护 |
| R | v1.3/REVIEW_V1.3.md | 评审证据 | 已读取，blob `17dab52c4000741c9124d6abc8078f2fe32873ae`；频率结论、P0 未修、禁止上机 |
| F | v1.3/ADR-25_策略频率50Hz.md | 频率设计证据 | 已读取，blob `abe6454ab05c21e0ce80eac940fc8ace953de895`；文件头 Proposed，M/R 已合并频率修订 |
| N | 跟随&导航系统接口文档_v1.0.md（23,649 bytes） | 内部算法 API | 未取得全文和哈希；仅依据本次明确给出的 ReID/GridMap/Twist/planner/follower/follow_local_path/execute_speed_cmd/10s 看门狗信息登记冲突；类型、签名、单位待原文复核 |
| H | PROMPT_FOR_GPT_INTERFACE_DESIGN.md | 设计任务书（非原始算法文档） | 本轮已打开全文 345 行；§1、§2.1、§3、§4、§8、§9 为 Stage 1 依据；§5–7 仅用于阶段边界 |

读取说明：A/T/S/M/R/F 为上一轮直接读取的仓库文件版本，六个指定路径均读取成功；本轮复用其读取结果，不声明已重新拉取最新提交。N 未随本轮上传，无法核验其实际字节数。H 开头和 §1/§5 称 N 为 23,649 bytes（501 行），§10 却称为 0 字节，二者矛盾；不能用 H 的摘要代替 N 原文。

权威顺序：proto/schema/HAL 合同 → 已确认产品接口 → IF-TS/IF-SEC 语义 → T1 证据 → 设计建议。该顺序只在各合同负责的边界内适用；MC 域内 proto/HAL 不自动覆盖产品外部接口命名。本文未重新核查独立 proto/schema/HAL 文件，也不改动它们。

源文档 A 中 T1 对标频次、优先级、枚举不是 Collie 验收值；正式 IF 条目优先于场景暂定名和合并边。N 原文缺失须在 Stage 2 前补读。本稿中的“继承”表示来源明确，“收敛”表示跨文档归一建议，“待定”表示未签发。

## 2. 角色与边界

```mermaid
flowchart TB
    subgraph B[大脑]
        AG[Agent / 任务规划]
    end
    subgraph P[软件平台]
        TE[task_engine / TaskState]
        SM[state_machine / SystemState]
        SEC[安全模块 / SafetyStatus]
    end
    subgraph C[小脑及授权输入]
        FL[follow / FollowState]
        NV[nav / NaviState]
        RC[RC 非 Task]
        subgraph MC[MC 运动控制域]
            A1[离散动作面]
            A2[连续速度面 / 输入源仲裁]
            SAFE[MC 本地保护]
            EX[运动执行与动作迁移]
            ST[McCommonState]
            A1 --> EX
            A2 --> EX
            SAFE --> EX
            EX --> ST
        end
    end
    HAL[HAL / 硬件执行与反馈]
    EX -->|唯一 MC 关节输出| HAL
    HAL -->|设备反馈| EX
    AG -->|task/request| TE
    TE -->|TaskState / 仲裁回执| AG
    TE -->|IF-TS-14| FL
    TE -->|IF-TS-14| NV
    FL -->|follow/state| TE
    NV -->|navi/state| TE
    TE -->|set_action / get_action| A1
    FL -->|set_input_source + velocity| A2
    NV -->|set_input_source + velocity| A2
    RC -->|set_input_source + velocity| A2
    ST -->|mc/common/state| TE
    ST -->|同一 mc/common/state| SEC
    ST -->|同一 mc/common/state| FL
    ST -->|同一 mc/common/state| NV
    SEC -->|安全限制| SAFE
    SEC -->|急停迁移请求| SM
    SM -->|system/state| TE
    SM -->|整机门控事实| SAFE
```

| 角色 | 职责 | 不承担 |
|---|---|---|
| 大脑 | 任务意图、仲裁回执、TaskState | 直接控制 MC、选择 Runner |
| task_engine | 任务准入、编排、抢占、取消与聚合；下发动作，授权技能 | 速度闭环、关节控制、代替 MC 宣告运动完成 |
| follow | 目标锁定、重识别、局部跟踪、持权发布速度 | MC Runner、直接驱动底盘、写 TaskState |
| nav | 定位/地图消费、规划、局部跟踪、持权发布速度 | MC Runner、直接驱动底盘、写 TaskState |
| MC | 执行运动参考、输入源仲裁、动作迁移、运动保护 | 全局规划、业务任务状态、全局 E_STOP |
| RC | 经身份与安全门控的人工实时运动控制 | Task、绕过控制权、直调 HAL |
| 安全模块 | 安全事实、限制、急停触发与迁移请求 | 产生业务速度、独立持有全局 E_STOP |
| state_machine | 整机状态迁移、全局 E_STOP | 轨迹规划、替代 MC 毫秒级保护 |
| HAL | 承接 MC 唯一关节输出、反馈及设备级保护 | 任务仲裁、接收 follow/nav/RC 业务命令 |

MC RT、Runner 位于运控域内；HAL 为 MC 下游设备边界。本图显式画出 HAL，不将 HAL 合同纳入此次业务接口矩阵。大脑不直连 MC，follow/nav/RC 不直连 HAL。VR、运镜及其他获准速度源复用 B 面，本期不扩展其专用接口。

## 3. L1–L4 接口分层

此编号用于接口边界，不等于 T 的 L0 整机 FSM 或状态层级；安全优先级不受编号限制。

| 层 | 参与方 | 合同 | 禁止 |
|---|---|---|---|
| L1 任务意图 | 大脑 ↔ task_engine | task/request、已有任务控制、task/state | 大脑直连 MC 或技能执行器 |
| L2 技能执行 | task_engine → follow/nav | IF-TS-14 生命周期、域专用绑定与配置 | 将技能当成 MC 动作或 Runner |
| L3 运动执行 | task_engine/follow/nav/RC ↔ MC | IF-TS-15；IF-TS-11 + velocity | 第三业务指令面、无权速度、直接关节控制 |
| L4 状态与安全 | MC/follow/nav/安全模块/state_machine → 获准订阅方；安全协同 | mc/common/state、follow/state、navi/state、system/state、safety/status；IF-SEC-01/02/03/06、IF-TS-05/06 | 安全模块发业务速度、MC 写全局 E_STOP |

## 4. 两个 MC 指令面

| 项目 | A 离散动作面 | B 连续速度面 |
|---|---|---|
| 目的 | 单一目标动作、形态迁移、表演 | 持续机体速度参考 |
| 入口 | /robot/mc/set_action | /robot/mc/set_input_source 后 /robot/mc/locomotion/velocity |
| 调用者 | task_engine（含短动作快速通道） | 获准 follow/nav、授权 RC |
| 查询与反馈 | get_action 按需查询；主动上报 mc/common/state | mc/common/state 权威控制权与运动事实；输入源查询只读 |
| 受理 | 受理不等于完成；MC 决定中间迁移 | 授权不等于已运动；有效参考须满足时效与安全 |
| 生命周期 | 不走速度续租；取消限时到达安全态 | 持有有效控制权与有效速度参考；断流保护性停止 |
| 正常退出 | 动作完成或安全取消 | 停止正常参考、确认安全退出、释放控制权 |
| 禁止混用 | 不连续调用 set_action 更新速度 | 不使用速度伪造站起、变形、舞蹈 |

如需先变形再导航，task_engine 分别执行独立动作步骤与连续技能步骤；follow/nav 不直接调用 set_action。set_safety_limit 仅约束运动，不能授予控制权或产生运动目标。

### 4.1 频率与时效

| 对象 | 基线 | 状态 |
|---|---|---|
| 策略 / Worker | 50 Hz / 20 ms | M/R/F；15/20 ms 预算非实测 |
| RT / HAL-PD / mc_safety | 200 Hz / 1 kHz / 100 Hz | 域内；RT 默认零阶保持（ZOH） |
| MC 主动状态 | 50 Hz + 同话题变化事件 | M D4.6，按 H 归一 |
| 速度参考 | A 建议 ≥10 Hz | 对标值，Collie 目标频率待签，不强制等于推理频率 |
| ControlLease | H/A 产品讨论基线静默 1000 ms；M 初值 500 ms，续租 ≤150 ms | Stage 1 按 1000 ms 对接讨论，最终取值 OP-03 待签；不宣称已实测 |
| 内部安全时效 | M SafetyLease 30 ms；HAL watchdog 15 ms | 域内保护基线，不作为外部速度 TTL；R 未完成 HIL |
| FollowState / NaviState | 事件+周期；nav 对标 2 s | 终态及时发布；心跳/超时待签 |
| TaskState / SystemState / SafetyStatus | TaskState ≥10 Hz 目标；后两者 1 Hz 级+事件 | T/S；低频状态不是实时急停执行链 |

RPC 受理时限、任务取消时限、ControlLease、速度样本有效期、MC 内部候选有效期及 SafetyLease 必须区分。25 ms 为 M 内部候选有效/保持基线，不是导航速度 TTL；10 s 算法看门狗不得成为 MC 运动保持期限。

## 5. 接口矩阵

Ixx 为本稿行索引，不新增官方 IF 编号。统一 `/robot/` 前缀。Service 的方向含对应应答；被动查询不属于主动上行。类型仅列接口类别与领域类型，不定义字段。

| ID | 接口 | 生产者 | 消费者 | 合同 owner | 类型 | 方向/层 | 频率/时限 | 主要状态 | 定义状态 | 失败 | 权威源 |
|---|---|---|---|---|---|---|---|---|---|---|---|
| I01 / IF-TS-01 | /robot/task/request | 大脑 | task_engine | task_engine | Service | 大脑→平台 L1 | 事件 | 任务受理裁决 | 继承 | 拒绝/确认/抢占返回；超时不假定执行 | T §5.7；A 表3-3 |
| I02 / IF-TS-02 | /robot/task/control | 获准任务调用方 | task_engine | task_engine | Service | 上游→平台 L1 | 事件 | 暂停/恢复/取消 | 继承 | 未授权拒绝；取消受理非终态 | T §5.7 FR-TS-06 |
| I03 / IF-TS-03 | /robot/task/state | task_engine | 大脑/APP | task_engine | Topic·TaskState | 平台→上游 L1 | ≥10 Hz 目标+事件 | 任务阶段/终态 | 继承 | 陈旧标未知，不虚构成功 | T §5.7/交付估算 |
| I04 / IF-TS-14 | /robot/task/executor/ctl（follow 逻辑端点） | task_engine | follow | follow | Service | 平台→小脑 L2 | start/pause/resume/cancel 事件 | 跟随启动/暂停/取消 | 收敛 | 未受理不上速度；取消超时升级 | T §5.7；A 表3-3 |
| I05 / IF-TS-14 | /robot/task/executor/ctl（nav 逻辑端点） | task_engine | nav | nav | Service | 平台→小脑 L2 | 同上 | 导航启动/暂停/取消 | 收敛 | 规划失败/不可达回报失败并退出 | T §5.7；A 表3-3 |
| I06 | /robot/follow/state | follow | task_engine | follow | Topic·FollowState | 小脑→平台 L4 | 事件+周期待签 | 锁定/跟踪/丢失/终态 | 收敛 | 丢目标/断流不假定运行或成功 | A 表3-2；T IF-TS-14 |
| I07 | /robot/navi/state | nav | task_engine | nav | Topic·NaviState | 小脑→平台 L4 | 对标2 s；终态事件建议 | 规划/导航/到达/失败 | 收敛 | 无路/定位失效/陈旧不得判到达 | A 表3-2；T IF-TS-14 |
| I08 / IF-TS-15 | /robot/mc/set_action | task_engine | MC | MC | Service | 平台→MC L3-A | 事件；限频待签 | 受理/拒绝/迁移 | 继承 | 拒绝/超时非完成；取消安全退出 | T §5.7；A 表3-3；M D4 |
| I09 / IF-TS-15 | /robot/mc/get_action | task_engine | MC | MC | Service 查询 | 平台↔MC L3-A | 按需 | 当前动作/切换就绪 | 继承 | 超时标未知；不盲目重发动作 | T §5.7；A 表3-3 |
| I10 / IF-TS-11 | /robot/mc/set_input_source | follow/nav/授权 RC | MC | MC | Service | 小脑/RC→MC L3-B | 申请/释放/查询事件 | 申请/授权/撤销/过期 | 收敛 | 无权/冲突拒绝；未授予不生效 | T §5.7；A 表3-3；M D4.4；H |
| I11 | /robot/mc/locomotion/velocity | 持权 follow | MC | MC（合同） | Topic·机体速度参考 | 小脑→MC L3-B | ≥10 Hz 对标 | 持权/参考有效 | 收敛 | 无权/过期/非法丢弃；断流保护停止 | A 表3-2；M D4.4/D6.1 |
| I12 | /robot/mc/locomotion/velocity | 持权 nav | MC | MC（合同） | Topic·同 I11 | 小脑→MC L3-B | 同 I11 | 持权/参考有效 | 收敛 | 同 I11；定位失效停止正常参考 | A 表3-2；M D4.4/D6.1 |
| I13 | /robot/mc/locomotion/velocity | 持权授权 RC | MC | MC（合同） | Topic·同 I11 | RC→MC L3-B | 连续待签 | 持权/参考有效 | 收敛 | 松手/失联/撤权安全停止，不建 Task | T §5.6.2；M D4.4；H |
| I14 | /robot/mc/common/state | MC | task_engine/follow/nav/安全模块 | MC | Topic·McCommonState | MC→平台/小脑 L4 | 50 Hz+变化事件 | 动作/形态/运动/源/保护 | 收敛 | 陈旧标未知，阻止新运动授权，不判成功 | A 表3-2；M D4.6；S IF-SEC-09；H |
| I15 / IF-SEC-01 | /robot/safety/trigger_estop | 授权 APP/RC/SDK/系统 | 安全模块 | 安全模块 | Service | 调用方→安全 L4 | 紧急事件 | 急停受理 | 继承 | 幂等受理；全局迁移看 I19，不等待任务终态 | S §12.7 |
| I16 / IF-SEC-02 | /robot/safety/release_estop | 授权人工入口 APP | 安全模块 | 安全模块 | Service | 人工→安全 L4 | 事件 | 解除受理/拒绝 | 继承 | 未确认/条件不足拒绝，不自动恢复 | S §12.7 |
| I17 / IF-SEC-03 | /robot/safety/status | 安全模块 | task_engine/APP/系统 | 安全模块 | Topic·SafetyStatus | 安全→系统 L4 | 1 Hz+事件 | 安全等级/事实 | 继承 | 失联保守门控；非 E_STOP 权威 | S §12.7 |
| I18 / IF-SEC-06 | /robot/mc/set_safety_limit | 安全模块 | MC | 安全模块（合同；MC 承接） | Service | 安全→MC L4 | 限制变化事件 | 限制生效/拒绝 | 继承 | 失败不放宽限制，必要时升级保护 | S §12.7；M D7 |
| I19 / IF-TS-05 | /robot/system/state | state_machine | task_engine/MC/全系统 | state_machine | Topic·SystemState | 平台→各域 L4 | 1 Hz+迁移事件 | 整机态/E_STOP | 继承 | 未知/非就绪禁止新运动 | T §5.7；S §12.7 |
| I20 / IF-TS-06 | /robot/system/migrate | 安全模块等授权方 | state_machine | state_machine | Service | 安全→整机 L4 | 事件 | 迁移受理/拒绝 | 继承 | 非法迁移拒绝，受理非完成 | A 表3-3；T/S §5.7/12.7 |
| I21 / IF-SEC-04 | /robot/safety/query | task_engine | 安全模块 | 安全模块 | Service | 平台↔安全 L4 | 按需 | 准入允许/拒绝 | 继承 | 不可用时保守门控 | S §12.7 |
| I22 | /robot/mc/get_current_input_source | 获准系统调用方（非大脑） | MC | MC | Service 查询 | 小脑/平台↔MC L3-B | 按需 | 当前持权源 | 待定 | 超时不推定持权 | A 表3-3；T IF-TS-11 |
| I23 / IF-TS-02 | /robot/task/cancel | 获准任务调用方 | task_engine | task_engine | Service（兼容候选） | 上游→平台 L1 | 事件 | 取消受理/拒绝 | 收敛 | 统一 I02 取消语义；不建立第二任务生命周期 | A 表3-3；T IF-TS-02 |
| I24 / IF-TS-14 | /robot/follow/task_ctrl | task_engine | follow | follow | Service（域绑定候选） | 平台→小脑 L2 | 事件 | 跟随启停 | 待定 | 拒绝不上速度；与 I04 不重复启动 | A 表3-3；T IF-TS-14 |
| I25 | /robot/follow/set_follow_task_biped | task_engine | follow | follow | Service（配置候选） | 平台→小脑 L2 | 事件 | 双足跟随配置受理/拒绝 | 待定 | 配置无效则不启动；不独立授予控制权 | A 表3-3 |
| I26 / IF-TS-14 | /robot/navi/set_task | task_engine | nav | nav | Service（域绑定候选） | 平台→小脑 L2 | 事件 | 导航启停 | 待定 | 与 I05 不重复受理；不可达回域状态 | A 表3-3；T IF-TS-14 |
| I27 | /robot/navi/load_map | 获准导航配置方（待签） | nav 地图服务 | nav | Service（前置配置） | 平台/域内→nav L2 | 按需 | 地图就绪/失败 | 待定 | 加载失败拒绝启动导航；不授予控制权 | A 表3-3 |
| I28 | /robot/perception/follow_candidates | 跟随感知 | follow | 跟随感知 | Topic（技能输入） | 感知→小脑 L2 | 约 30 Hz 对标 | 候选有效/缺失 | 背景输入 | 无有效目标时 follow 不启动或退出；不直达 MC | A 表3-2 |
| I29 | /robot/odom/status | 定位模块 | task_engine/follow/nav | 定位模块 | Topic（门控输入） | 定位→平台/小脑 L4 | 状态变化事件 | 可信/不可信 | 背景输入 | 定位失效时拒绝新任务，运行中停止正常参考并请求取消/暂停 | A 表3-2；T FR-TS-07 |

I04/I05 是逻辑绑定，不表示已裁决两个物理同名服务；I11–I13 是同一速度合同。I22 是否保留独立兼容名待定。I02 为已有任务控制，新任务只走 I01。安全接口不构成大脑直连 MC。矩阵共 29 行，含 22 行核心合同/逻辑绑定及 7 行兼容或输入边界。I23–I27 是待确认绑定或配置，不代表独立新增入口；I28/I29 不是 MC 合同。合同 owner 负责接口语义维护；IF-TS/IF-SEC 的协议裁决仍归相应平台域，表内承接 owner 负责域内行为。共享话题的多个合法生产者须按来源单独授权，同一运动资源仅一个有效持权源。

### 5.1 IF-TS-14 逻辑契约与候选物理绑定

| 逻辑契约 | 候选绑定 | Stage 1 范围 |
|---|---|---|
| follow 生命周期 | follow/task_ctrl | 主生命周期映射候选，不与 executor/ctl 重复受理 |
| follow 双足参数 | follow/set_follow_task_biped | 配置层候选，不单独启动技能 |
| nav 生命周期 | navi/set_task | 主生命周期映射候选，不与 executor/ctl 重复受理 |
| nav 地图准备 | navi/load_map | 前置配置，不属于 start/pause/resume/cancel 本身 |

具体物理主入口、服务名称与兼容关系留待 Stage 2 签发。

## 6. 状态所有权

| 状态 | 唯一 owner | 权威发布 | 主要消费者 | 能证明 | 不能替代 |
|---|---|---|---|---|---|
| TaskState | task_engine 任务运行时 | task/state（聚合代发布） | 大脑/APP | 业务生命周期、终态 | 运动事实、全局急停 |
| FollowState | follow | follow/state | task_engine | 目标/跟踪与执行阶段 | 本体已停稳、TaskState |
| NaviState | nav | navi/state | task_engine | 规划、跟踪、到达/失败 | 实际运动、TaskState |
| McCommonState | MC | mc/common/state | task_engine/follow/nav/安全模块 | 动作、形态、运动、控制权及本地保护 | 业务终态、全局 E_STOP |
| SystemState | state_machine | system/state | 全系统 | 整机状态、全局 E_STOP | MC 局部保护 |
| SafetyStatus（补充） | 安全模块 | safety/status | MC/task_engine/APP/系统 | 安全等级、事实与限制 | 全局 E_STOP 或实际停稳 |
| ActionEpoch（域内） | MC RT | 不对外新增话题 | MC 内部 | 动作接管版本 | 产品任务 ID、TaskState |

TaskState 的业务实例标识与仲裁授权凭据应分开理解；具体 task_id/token 合同待 OP-05。FollowState 0–7、NaviState 0–8 是任务书引用的对标范围，不在 Stage 1 冻结枚举数值。大脑只通过 task_engine 获取任务及所需状态镜像，不直接调用 MC；若产品需只读透传 McCommonState，订阅授权和路径另签。

task_engine 只依据域事实迁移自身 TaskState，不代写其他状态。域到达不等于机器人已停稳；须结合 MC 退出事实、域完成条件与控制权释放结算。MC 本地保护可先于全局 E_STOP 生效。

## 7. 四条时序总览

### 7.1 Follow

```mermaid
sequenceDiagram
    participant B as 大脑
    participant T as task_engine
    participant F as follow
    participant M as MC
    B->>T: task/request（跟随）
    T-->>B: 仲裁结果
    alt 获准且形态安全就绪
        T->>F: IF-TS-14 start
        Note over F: 锁定目标，准备局部跟踪
        F->>M: set_input_source（申请）
        M-->>F: 授权结果
        alt 持权
            loop 目标与控制权有效
                F->>M: locomotion/velocity
                M-->>F: mc/common/state
                M-->>T: mc/common/state
                F-->>T: follow/state
                T-->>B: task/state
            end
            Note over F,M: 到达/取消/丢目标，停止正常运动并确认安全退出
            F->>M: set_input_source（释放）
            F-->>T: follow/state（域终态）
            M-->>T: mc/common/state（退出事实）
            T-->>B: task/state（业务终态）
        else 未获权
            F-->>T: follow/state（等待或失败）
        end
    end
```

若需变形，task_engine 先走 §7.3，follow 不直接发变形指令；目标丢失不无限发送旧参考。

### 7.2 Nav

```mermaid
sequenceDiagram
    participant B as 大脑
    participant T as task_engine
    participant N as nav
    participant M as MC
    B->>T: task/request（导航）
    T-->>B: 仲裁结果
    alt 获准
        T->>N: IF-TS-14 start
        Note over N: 定位、地图、路径准备
        alt 路径有效
            N->>M: set_input_source（申请）
            M-->>N: 授权结果
            alt 持权
                loop 跟踪有效
                    N->>M: locomotion/velocity
                    M-->>N: mc/common/state
                    M-->>T: mc/common/state
                    N-->>T: navi/state
                end
                Note over N,M: 到达/失败/取消，安全停止
                N->>M: set_input_source（释放）
                M-->>T: mc/common/state
                N-->>T: navi/state（域终态）
            else 未获权
                N-->>T: navi/state（等待或失败）
            end
        else 不可达或定位失效
            N-->>T: navi/state（失败）
        end
        T-->>B: task/state
    end
```

导航绕障属于规划域，不代表安全模块批准所有运动；定位失效不能以旧速度继续导航。

### 7.3 Action

```mermaid
sequenceDiagram
    participant B as 大脑
    participant T as task_engine
    participant M as MC
    B->>T: task/request（站起/变形/表演）
    T-->>B: 仲裁结果
    alt 获准
        T->>M: set_action（单一目标）
        M-->>T: 受理或拒绝
        alt 受理
            Note over M: MC 决定合法中间迁移
            loop 尚未达到完成条件
                M-->>T: mc/common/state
                opt 按需查询
                    T->>M: get_action
                    M-->>T: 当前动作查询结果
                end
            end
        end
        T-->>B: task/state（完成或失败）
    end
```

站立/平衡等持久动作与有限表演动作不可仅凭 RUNNING 作相同完成判断；取消走 IF-TS-15 既有语义，具体绑定待签。

### 7.4 抢占 / 取消 / 急停

```mermaid
sequenceDiagram
    participant T as task_engine
    participant X as 当前技能或动作执行方
    participant R as 授权 RC
    participant M as MC
    participant S as 安全模块
    participant G as state_machine
    alt 业务取消或抢占
        T->>X: IF-TS-14 cancel 或 IF-TS-15 取消语义
        Note over X,M: 停止正常参考/安全退出并释放控制权（连续技能）
        X-->>T: 域退出事实（动作以 MC 状态为准）
        M-->>T: mc/common/state
        alt 安全交接确认
            Note over T,M: 旧任务结算；新任务重新准入授权
        else 取消超时
            Note over T,M: 失败、撤业务授权、升级保护，不放行冲突运动
        end
    else RC 抢占速度源
        R->>M: set_input_source（申请）
        Note over M: 撤旧权并确认安全交接
        M-->>T: mc/common/state（旧源失权）
        T->>X: 取消旧连续任务
        M-->>R: 授权结果（交接后）
        R->>M: locomotion/velocity
    else 急停
        R->>S: trigger_estop
        par MC 本地保护
            Note over M: 本地故障及硬件保护独立生效
        and 全局迁移
            S->>G: system/migrate（E_STOP）
            G-->>M: system/state
            G-->>T: system/state（E_STOP）
        end
        S-->>T: safety/status
        M-->>T: mc/common/state
        T->>X: 保护性取消（不阻塞急停）
        Note over S,G: 人工解除及安全检查，不自动恢复任务
    end
```

X 为逻辑执行方，动作时 X 与 MC 同属一域，并不引入独立动作执行器。RC 不创建 Task。软件急停到 MC 的及时保护通道与反应时间待联合签发，不能以 1 Hz SystemState 心跳作为唯一实时急停链路。

## 8. 冲突表

### 8.1 内部算法文档

以下依据完整任务书 H §2.1 的摘要及约束，而非原文件逐行审计；未读取的具体类型、签名及行号不编造。

| 文档写法 | 问题 | 设计处理 |
|---|---|---|
| ReID | 属于目标身份识别，不是运动控制目标 | 留在 follow/感知域，不新增 MC 接口 |
| GridMap | 地图与规划数据，不等于 MC 运动参考 | 留在技能算法域，具体类型/坐标待核 |
| Twist | 几何速度类型本身不能保证授权、时效、参考坐标和形态约定 | 保留内部六维速度数学量；外部仅允许平面前向、侧向、偏航速度参考，坐标、单位与类型待签；不在本阶段定义字段 |
| planner / follower | 内部算法不是系统任务或 MC Runner | follow/nav 封装，IF-TS-14 控制生命周期，失败归域状态 |
| follow_local_path | 局部跟踪边界，不应延伸到硬件执行 | 内部算法止于 follow_local_path，输出运动参考 |
| execute_speed_cmd 直接驱动底盘 | 绕过控制权、形态和 MC 安全检查 | 不作为 MC 外部合同；follow_local_path → Twist → 技能侧输出适配 → locomotion/velocity；须先持有输入源控制权，适配仅表示边界、不设计实现 |
| watchdog_timeout: 10（s） | 算法级超时不等于安全保持非零参考的时限；与 1000 ms 讨论基线、HAL 15 ms 不同层 | 仅算法层兜底，不采用为 MC 租期或速度 TTL，另签断流保护 |
| kinematics: mecanum | 算法默认底盘模型不能代表 Collie 轮足及双足形态 | 运动学由机器人描述及形态配置决定；外部只传规范运动参考 |
| 缺任务授权、来源、时效、状态与急停语义 | Python 内部 API 不覆盖系统执行合同 | 不合并内外文档；由任务、输入源、状态、安全既有接口补足 |
| ColorImage/DepthImage/TargetMask/MapPoint/RobotPose/PointCloud | 感知/定位/规划中间类型，与 MC 执行接口不同 | 留在技能域；类型与坐标定义待 N 原文核验 |

### 8.2 系统架构与 MC V1.3

| 文档写法 | 问题 | 设计处理 |
|---|---|---|
| M D6.1 四 RPC SetBehavior/SetVelocity/GetState/SetSafety | 与 IF-TS-11/15 不同，容易多入口 | 系统只暴露两面；旧名限域内或受控兼容映射；安全和查询不属业务命令 |
| M D6.1 MotionStatus + MotionEvent 双流 | 与 MC 唯一主动上行冲突 | MotionStatus 对齐 McCommonState；同一话题承载变化可见性，独立事件仅域内审计 |
| A §3.8.1 领路经 set_action；T 图 5-1 合并边 | 将连续技能误作离散动作 | 领路/导航/跟随走 IF-TS-14；变形独立走 IF-TS-15 |
| A follow/task_ctrl、set_follow_task_biped、navi/set_task；T executor/ctl | 双生命周期入口风险 | IF-TS-14 为唯一逻辑契约；域绑定与配置兼容待签 |
| A set_motion/set_preset_motion；M SetBehavior/OverlayRequest | 可能另立第三业务面 | 均归离散动作面，兼容名不能形成独立业务入口 |
| A 避障直接叠写 velocity、不抢输入源 | 多发布者可能破坏独占性 | 约束持权源或 MC 受信安全限制；不赋予独立速度写入权 |
| A 静默 1000 ms；M 500 ms/续租 ≤150 ms | 租期及速度新鲜度未统一 | 分开签发，测试后定值，不使用 N 的 10 s |
| A set_action 含急停对标；S trigger/release_estop | 普通动作与整机 E_STOP 混淆 | 全局急停及解除走 S/state_machine，MC 自治保护不写全局状态 |
| M 本地遥控可发站立/停止动作 | RC 非 Task 与动作统一出口的范围差异 | RC 默认走速度面，急停走安全入口；特定姿态权限待拍板 |
| A nav 2 s 对标、另列 get_current_input_source | 心跳不足以保证及时终态；查询重复 | 域终态事件、统一权威；查询绑定待签 |

### 8.3 失败责任边界（仅责任分工，不冻结详细状态机）

| 事件 | 检测方 | 反应方 | 记录责任 |
|---|---|---|---|
| 目标丢失 | follow | follow 减速/停止正常参考，task_engine 裁决暂停或取消；MC 独立检查参考时效 | follow 域状态、task_engine 任务历史 |
| 定位不可信/路径不可达 | 定位模块 / nav | nav 停止正常参考；task_engine 拒绝或终止任务 | 定位质量、NaviState、任务历史 |
| RC 抢占/速度源失联 | MC 输入源仲裁 | MC 撤权及保护性停止；技能停止发布，task_engine 结算暂停或取消 | MC 运动事实及任务历史 |
| 取消超时/动作失败 | task_engine / MC 或技能 | task_engine 撤任务授权；MC 保持本地保护，未确认安全退出不授予冲突运动 | 域状态、MC 状态、任务历史 |
| 全局急停 | 安全模块 / 硬件 / MC 本地保护 | state_machine 迁移全局态；MC 独立保护；task_engine 保护性取消 | 安全审计、整机状态、MC 本地事实、任务历史 |
| 伪造/重复/乱序/过期 | 接口承接方 | 承接方拒绝无效请求，不重复执行或延长运动许可 | 承接域审计；业务影响归 TaskState |
| 低电/过热 | 安全模块及设备监测 | 安全模块限制，task_engine 门控或取消；MC 执行本地保护 | 安全事实、任务历史、MC 状态 |

## 9. 待拍板问题（8 项）

| ID | 问题 | 建议 | 联合确认方 |
|---|---|---|---|
| OP-01 | IF-TS-14 物理端点（follow/task_ctrl 与双足配置合并或两层、nav/set_task 与 load_map）、旧 RPC 如何归一？ | T/S 系统名为合同，旧名仅受限兼容/域内映射 | 平台、MC、follow/nav |
| OP-02 | 速度参考坐标系、参考点、单位、四足/双足合法方向？ | 明确形态相关机体参考系，与 URDF/TF 和训练合同核对；未知形态禁运动 | MC、导航、跟随、定位 |
| OP-03 | 速度频率、样本 TTL、ControlLease、续租和断流时限？ | 以 ≥10 Hz、1000 ms 产品讨论基线对比 M 500 ms/150 ms；速度 TTL 独立且先于租权失效约束非零参考 | MC、导航、跟随、RC、安全 |
| OP-04 | 两级仲裁、优先级、RC 抢占后 pause/cancel、特定姿态权限？ | 任务授权与资源控制权独立；RC 不建 Task，默认不直接发姿态动作；RC 抢占先停旧源，业务暂停/取消策略待签 | task_engine、MC、RC、安全 |
| OP-05 | 取消、持久动作完成、技能终态与停止确认时限？task_id 与 token、域状态映射由谁维护？ | task_engine 维护任务状态映射与授权标识语义；MC/技能提供权威事实，超时不判成功 | task_engine、MC、follow/nav |
| OP-06 | 软件急停及时保护链、解除、安全限制及避障归口？ | 全局 E_STOP 唯一 owner；本地保护独立；不因业务取消延迟急停 | 安全、state_machine、MC、感知 |
| OP-07 | NaviState 2 s 周期是否足够、跟随丢失 3 s 防抖、导航暂停/低功耗与 MC SAFE_HOLD/DAMPING 如何解耦？ | 域终态事件加速，3 s 仅对标不冻结；技能暂停不直接指定 MC 保护态；MC 50 Hz 同话题事件，陈旧标未知 | task_engine、MC、follow/nav |
| OP-08 | N 原文缺失及 M P0/HIL 风险如何关闭？ | Stage 2 前补读原文、核验类型与冲突；协议评审不构成实机批准 | 导航、跟随、MC、评审负责人 |

## 10. 非目标与阶段闸门

不写 proto/msg/srv 字段、枚举数值、错误码表、QoS、序列化或跨进程实现；不写 Runner 实现、训练、规划算法、控制器、驱动、HAL 协议或部署代码；不修改其他架构文件、不创建仓库；不将 N 的内部 API 升格为系统合同；不扩展全量感知、地图管理、语音或灯语；不批准未验证的双足/变形资产。保留 R 的 can_exit P0、WCET、ZOH HIL 与实机安全限制。

### Stage 1 自查

| 检查项 | 结果 |
|---|---|
| 接口方向、生产者/消费者/合同 owner、主要状态及失败 | 已登记；共享协议及未签物理端点有标注 |
| 大脑不直连 MC；两业务指令面无混用 | 通过文档边界检查 |
| 五类指定状态无第二 owner | 通过文档边界检查 |
| 取消/抢占/急停和故障责任 | 已登记；时限和物理急停通道待签 |
| N 原文核验 | 未通过，任务书摘要不能代替原文 |
| 评审裁决和实机批准 | 未通过，8 项待确认；P0/HIL 不在本阶段关闭 |

Stage 1 仅本文件。OP-01–08 与原文输入缺口经确认后方进入 Stage 2；本阶段不提前交付详细合同或实现。
