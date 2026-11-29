# MC 接口所有权矩阵（运控接口负责人视角）

> 目的：把“MC 自己能定”与“必须和大脑/小脑/平台谈”分开。  
> 用法：对外讨论时只带这张表 + MC 自有接口清单；不要把 TaskState/FollowState/NaviState 的内部语义当成 MC 合同。

| 领域 | MC 是否拥有 | MC 可以定义/保证 | 对端/owner | 当前状态 |
|---|---|---|---|---|
| 动作型入口 `set_action/get_action` | **是（API 面）** | 请求受理、action_id 解析、执行状态、取消边界、受理≠完成 | task_engine 选动作；Registry/Manifest 定资产 | MC 自有，字段待 Stage 2 |
| 连续速度入口 `set_input_source` | **是（仲裁语义）** | source 登记、优先级、超时、释放、抢占、查询不授权 | follow/nav/RC 提供 source 名/优先级；平台定权限 | MC 自有，1000ms/TTL 待签 |
| 连续速度 `locomotion/velocity` | **是（消息合同）** | 字段、`source/seq/stamp/frame/ttl/level`、有效性、拒收、失效保护 | follow/nav/RC 产生速度；导航/跟随定目标 | MC 自有，frame/单位待签 |
| `mc/common/state` | **是（唯一主动上行）** | 字段、50Hz、时效、陈旧标记、动作/速度/保护事实 | task_engine 聚合；HMI/follow/nav 订阅待授权 | MC 自有，订阅方待签 |
| 输入源租期/ControlLease | **是（内部）** | 外部 1000ms 源租期；内部 500/150ms 资源租约；两者分开 | 对端只需遵守 source 规则 | 内部，不暴露 |
| SafetyLease / 本地保护 | **是（内部）** | 本地安全许可、失效停车、保护优先级 | 平台 Safety 提供安全事实/E-stop | MC 内部，安全链待签 |
| 唯一 HAL writer | **是** | 只有 MC RT 写正常关节命令；HAL 可拒收/看门狗 | HAL/设备 | MC 内部 |
| SystemState / 全局 E_STOP | **否** | 只消费门控事实；不发布第二份 | state_machine | 平台 owner |
| TaskState / 任务仲裁 / 取消 | **否** | 只接收 task_id/token 和取消事实；不定义任务状态机 | task_engine | 平台 owner |
| FollowState / NaviState | **否** | 只作为对端域状态引用；不冻结枚举/迁移 | follow/nav | 对端 owner |
| IF-TS-14 物理主入口 | **否（MC 不拍板）** | MC 只接收 `set_action` 或 `set_input_source+velocity` | 平台 + follow/nav | 对端待谈 |
| follow/nav 内部算法（ReID/GridMap/Twist/plan/follow） | **否** | 只保留适配边界：`follow_local_path→Twist→VelocityPublisherAdapter→velocity` | 小脑算法域 | 参考，不进入 MC 合同 |
| `execute_speed_cmd` | **否** | 仅仿真/台架内部函数，禁止接产品 HAL | 小脑算法域 | 明确排除 |
| RC | **部分** | 作为高优先级速度源；不创建 Task；不直写 HAL | RC/平台权限 | 权限待签 |
| HMI 订阅 | **否** | MC 提供只读状态；是否直订由平台授权 | 平台/HMI | 待签 |
| P0 / WCET / HIL | **是（MC 内部质量）** | P0 未修、50Hz 未实测、HAL 未签收必须保留 | MC/测试 | 不能上机 |

## 对端必须回答的问题

### 给 task_engine / 平台

1. `task_id` 与 `token` 的边界？谁生成、谁校验、是否跨重启？
2. 动作型任务与连续技能的分流规则？谁决定走 `set_action` 还是 `set_input_source`？
3. 取消是 `task/control` 还是 `task/cancel`？是否只保留一个主入口？
4. `TaskState` 到 `McCommonState` 的映射由谁维护？MC 只提供哪些事实？
5. RC 抢占后，follow/nav 是 pause 还是 cancel？谁结算？

### 给 follow/nav

1. source 名、优先级、超时、续租频率？
2. 速度频率、样本 TTL、坐标系、参考点、四足/双足方向？
3. 目标丢失/到达/失败时，先停速度还是先发域状态？停止确认谁负责？
4. 是否需要直订 `mc/common/state`？订阅哪些字段、什么权限？
5. `IF-TS-14` 物理入口选 `executor/ctl` 还是 `follow/task_ctrl`/`navi/set_task`？

### 给大脑

1. 只通过 `task/request` 提交任务，是否接受？
2. 任务参数/确认/取消的回执格式？
3. 是否需要只读 `mc/common/state`，还是只读 `task/state`？

### 给 Safety / state_machine

1. SystemState/E_STOP 的发布频率与门控事实？
2. 软件急停到 MC 的及时保护通道？是否独立于 1Hz 心跳？
3. SafetyStatus 的订阅/查询边界？

## 一句话

**MC 负责“怎么安全地执行一个动作或一个速度”，不负责“任务怎么仲裁、跟随怎么规划、导航怎么决策”。**
