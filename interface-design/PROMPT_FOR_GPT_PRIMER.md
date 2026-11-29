# 给 GPT 的任务书：写一份“软件外行也能看懂”的 Collie 运控接口补课讲义

> **角色**：你很会写技术科普，但不懂 Collie 内部实现。  
> **读者**：Collie 运控接口负责人，非软件背景，不写代码。  
> **目标**：读完后能听懂大脑/小脑/平台/运控的接口会议，能判断“哪些是 MC 该定的，哪些是对方领域该定的”。  
> **不是**：不是系统设计、不是字段规格、不是代码说明、不是算法讲义。

---

## 0. 写作要求

1. **先讲故事，再给术语**：每章先用一个生活类比，再落到 Collie 的例子。
2. **不假设读者懂编程**：出现 `Topic/Service/Message/API/Lease/TTL` 等词，第一次必须用一句大白话解释。
3. **不写代码**：可以出现接口名（如 `set_input_source`），但不要写 proto/msg/代码块。
4. **每章固定结构**：
   - 一句话结论；
   - 一个生活类比；
   - 一个 Collie 场景；
   - 一个常见误解；
   - 一张小表/小图（Mermaid 或表格）。
5. **不替 MC 决定对端内部**：TaskState/FollowState/NaviState、任务仲裁、IF-TS-14 物理入口，都写成“对端领域决定，MC 只消费/引用”。
6. **不把内部算法 API 当外部合同**：`execute_speed_cmd`、`Twist`、`follow_local_path` 只作内部算法例子。
7. **长度**：8,000–12,000 中文字；10 章左右；读起来 30–40 分钟。
8. **结尾必须有一页速查表 + 10 个自测问题 + 5 个可以带去开会的问题。**

---

## 1. 必须讲清的 12 个概念

按这个顺序讲，不要一上来堆缩写：

1. **接口/合同**：两个人怎么交接，不是谁怎么干活。
2. **外部接口 vs 内部 API**：对外菜单 vs 后厨配方。
3. **Service / Topic / Message**：点菜、广播、包裹，三种通信方式。
4. **动作型命令 vs 连续速度命令**：按按钮 vs 握方向盘。
5. **状态不是命令**：TaskState / FollowState / NaviState / McCommonState / SystemState 各是什么。
6. **控制权/租约/看门狗**：方向盘只能一个人握；松手多久算失权。
7. **source / priority / timeout / seq / stamp / frame / TTL / level**：为什么速度包要带这些“身份证”。
8. **MC 的唯一出口**：为什么只有 MC 能写 HAL，别人只能提请求/候选。
9. **两个指令面**：`set_action` 与 `set_input_source + locomotion/velocity` 为什么不能混。
10. **内部算法 API**：`Twist`、`follow_local_path`、`execute_speed_cmd` 是什么，为什么不能直接接底盘。
11. **三个时间尺度**：50Hz 策略/Worker、200Hz RT、1kHz 设备目标；ZOH 是什么。
12. **失败与安全**：目标丢失、odom 不可信、RC 抢占、源超时、取消、E_STOP 各谁负责。

---

## 2. 章节结构（建议）

### 第 0 章：一张图看懂谁是谁

- 大脑（Agent/任务规划）
- task_engine（任务受理/仲裁）
- 小脑 follow/nav（技能执行器）
- MC（运控：动作/速度/保护）
- HAL/电机
- state_machine / Safety

用“公司组织”类比：老板/项目经理/外勤/司机/车/安全员。

### 第 1 章：接口不是“谁写代码”，是“怎么交接”

- 生活类比：餐厅点菜；插座；快递面单。
- 接口三件事：谁发起、谁接收、失败怎么办。
- 接口不规定后厨怎么做菜。

### 第 2 章：Service、Topic、Message 到底是什么

- Service：点菜，等回执；
- Topic：广播，谁订阅谁听；
- Message：包裹里的字段；
- 事件：状态变化通知。
- Collie 例子：`set_action` 是 Service；`mc/common/state` 是 Topic；`LocomotionVelocity` 是 Message。

### 第 3 章：外部接口 vs 内部 API

- 外部接口：大脑/平台/小脑能看到的菜单；
- 内部 API：小脑算法包里的函数，像后厨配方；
- N 文档（跟随&导航接口）是**内部算法 API**，不是 MC 外部合同；
- 一张表：`set_action`（外部）/ `follow_local_path`（内部）/ `execute_speed_cmd`（内部，且不能接产品底盘）。

### 第 4 章：两个 MC 指令面

- 动作型：站立、姿态、舞蹈、全身动作 → `set_action/get_action`；
- 连续型：跟随、导航、遥控、VR → `set_input_source + locomotion/velocity`；
- 类比：电梯按钮 vs 方向盘；
- 为什么不能混：动作有“完成”，速度是持续流；混了就没有唯一完成判定和控制权。

### 第 5 章：状态不是命令

- `TaskState`：任务到哪一步（task_engine 拥有）；
- `FollowState`：跟随跟到哪（follow 拥有）；
- `NaviState`：导航到哪（nav 拥有）；
- `McCommonState`：车况/动作/输入源/保护（MC 拥有）；
- `SystemState/E_STOP`：整车安全态（state_machine 拥有）；
- 类比：行程、导航、跟车、仪表盘、整车安全灯；
- 常见误解：`NaviState=到达` ≠ 机器人已停稳；`McCommonState` ≠ 任务状态。

### 第 6 章：控制权、租约、看门狗

- 方向盘只能一个人握；
- `source`：谁在发；
- `priority`：谁优先；
- `timeout/lease`：多久没续就失权；
- `InputSourceLease`（产品 1000ms）vs `ControlLease`（内部 500/150ms）；
- RC 抢占：先停旧源，再交接；技能收到 pause/cancel；
- 常见误解：`set_input_source` 成功 ≠ 永久拥有；查询 ≠ 授权。

### 第 7 章：速度包为什么要带“身份证”

- `seq`：第几帧，防乱序；
- `stamp`：什么时候发的，防旧包；
- `frame`：在哪个坐标系，防方向错；
- `TTL`：多久过期，防“保持旧速度”；
- `level`：档位/限速；
- 类比：快递面单（谁寄、什么时候、寄到哪、保质期）；
- 没有这些，MC 无法判断“这个速度还能不能用”。

### 第 8 章：一条速度从哪来

- follow/nav 申请 `set_input_source`；
- 每帧发 `locomotion/velocity`；
- MC 做输入源仲裁、时效/坐标/限幅/安全门控；
- 唯一 writer 写 HAL；
- 内部算法：`follow_local_path → Twist → VelocityPublisherAdapter → velocity`；
- `execute_speed_cmd` 只仿真/台架，不能接产品 HAL；
- `Twist` 是内部数学量，不是外部合同；`linear_x→forward_velocity`、`linear_y→lateral_velocity`、`angular_z→angular_velocity`。

### 第 9 章：一条动作从哪来

- task_engine 选动作 → `set_action` → MC 执行；
- 受理 ≠ 完成；
- `get_action` / `McCommonState` 看执行事实；
- 动作型不占输入源租期；
- 常见误解：`ACCEPTED` 不是“站好了”。

### 第 10 章：失败与安全

- 目标丢失：follow 减速/停，task_engine 决定 pause/cancel；MC 只检查参考时效；
- odom 不可信：nav/定位停，task_engine 取消；MC 不用旧速度；
- RC 抢占：MC 撤权，技能停；
- 源超时：1000ms 失权；速度 TTL 先失效；
- 取消：task 控制 → 技能停 → 释放 source → MC 停；
- E_STOP：state_machine 权威；MC 本地保护；硬件急停独立；
- 常见误解：软件取消不能代替急停；本地保护不能发布全局 E_STOP。

### 第 11 章：你作为 MC 接口负责人，要定什么/不谈什么

- 你要定：动作/速度入口、输入源仲裁、`McCommonState`、唯一 writer、本地保护、超时/乱序/限幅；
- 你要谈：task_id/token、取消、TaskState 映射、IF-TS-14 物理入口、follow/nav 的 source/频率/坐标、RC 优先级、HMI 订阅；
- 你不谈：TaskState/FollowState/NaviState 内部、任务仲裁、follow/nav 算法、平台 E_STOP；
- 一张 `MC-owned / peer-owned / platform-owned / reference-only` 表。

### 第 12 章：一页速查 + 自测

- 10 个术语：接口、Service、Topic、Message、set_action、set_input_source、velocity、McCommonState、TaskState、E_STOP；
- 5 条铁律；
- 10 个自测问题；
- 5 个带去开会的问题。

---

## 3. 必须使用的 Collie 例子

至少用这些具体名字，不要只讲抽象：

- `quad_stand` → 动作型；
- `follow` → 连续型；
- `navi` → 连续型；
- `RC` → 高优先级速度源；
- `set_action/get_action`；
- `set_input_source/get_current_input_source`；
- `locomotion/velocity`；
- `mc/common/state`；
- `TaskState/FollowState/NaviState/McCommonState/SystemState`；
- `execute_speed_cmd`（反例：不能接产品底盘）；
- `Twist`（内部数学量）；
- P0 `can_exit`（只说明“未修，不能上机”，不展开代码）。

---

## 4. 写作风格

- 用“你”对读者说话；
- 每章开头一句“这章只回答一个问题：……”
- 每章结尾一句“记住这一句：……”
- 不堆缩写；缩写第一次出现必须全称 + 大白话；
- 可以用“餐厅/快递/开车/公司组织”类比，但每个类比只用一个，不要混；
- 不写“显然/众所周知”；
- 不确定的地方标“待与对端确认”，不要编。

---

## 5. 输出文件

只交一个文件：

`00_PRIMER_FOR_NON_SOFTWARE.md`

不要写 `00_MC_INTERFACE_BOUNDARY.md`，不要写字段表，不要写实现。

---

## 6. 最短启动语

```text
你是一个很会写技术科普的作者。请为“Collie 运控接口负责人（非软件背景、不写代码）”写一份独立补课讲义：00_PRIMER_FOR_NON_SOFTWARE.md。

要求：
- 8,000–12,000 中文字，10–12 章，30–40 分钟能读完；
- 先类比、再术语、再 Collie 例子；每章“一句话结论 + 生活类比 + Collie 场景 + 常见误解 + 小表/小图”；
- 必须讲清：接口/合同、Service/Topic/Message、外部接口 vs 内部 API、动作型 vs 连续速度、TaskState/FollowState/NaviState/McCommonState/SystemState、控制权/租约/看门狗、source/priority/timeout/seq/stamp/frame/TTL/level、唯一 HAL 出口、Twist/execute_speed_cmd/follow_local_path、50/200/1000Hz、失败与安全；
- 必须用 Collie 名字：set_action/get_action、set_input_source、locomotion/velocity、mc/common/state、quad_stand、follow、navi、RC；
- 明确：N 文档是内部算法 API，不是外部合同；execute_speed_cmd 不能接产品底盘；
- 明确：TaskState/FollowState/NaviState 是对端领域，不是 MC 合同；
- 不写代码、不写 proto/msg 字段、不写实现；
- 结尾：一页速查表 + 10 个自测问题 + 5 个带去开会的问题。

先读这些在线材料再写：
https://raw.githubusercontent.com/bgzou/motion-runner-arch-review-20261122/main/interface-design/00_INTERFACE_SCOPE_AND_MATRIX_v3.md
https://raw.githubusercontent.com/bgzou/motion-runner-arch-review-20261122/main/interface-design/APPENDIX_A_INTERNAL_API.md
https://raw.githubusercontent.com/bgzou/motion-runner-arch-review-20261122/main/interface-design/MC_INTERFACE_OWNERSHIP_MATRIX.md
https://raw.githubusercontent.com/bgzou/motion-runner-arch-review-20261122/main/interface-design/REVIEW_INTERFACE_STAGE1_V3.md

只交 00_PRIMER_FOR_NON_SOFTWARE.md。
```
