# 审阅意见：MC 接口边界 + 非软件背景补课讲义

**对象**：
- `00_MC_INTERFACE_BOUNDARY.md`（32,548 bytes / 255 行）
- `00_PRIMER_FOR_NON_SOFTWARE.md`（46,505 bytes / 477 行）

**结论**：
- **MC 边界：94/100，可进入“你审阅 + 对端讨论”阶段。**
- **补课讲义：93/100，适合作为你的学习材料。**
- **现在不建议再让 GPT 往下写字段；该你审阅、学习和找对端确认了。**

---

## 1. MC 边界做对了什么

1. **范围收口**：只定义 MC 自有接口、对端义务、待签事项，不替 task_engine/follow/nav 决定内部状态机。
2. **两个指令面清楚**：`set_action/get_action` 与 `set_input_source + locomotion/velocity` 不混。
3. **MC 自有**：两个写入口、两个查询、速度话题、`mc/common/state`、输入源仲裁、ControlLease/SafetyLease、唯一 HAL writer。
4. **平台安全输入单列**：`set_safety_limit`、`system/state`、软件急停保护输入归 platform-owned，MC 只承接，不抢协议 owner。
5. **四类所有权矩阵**：覆盖 I01–I29，`MC-owned / peer-owned / platform-owned / reference-only` 清楚。
6. **9 个 TBD**：每个都有“为什么 MC 不能单方面定 / 找谁 / 最晚阶段”，没有假装闭环。
7. **8 个会议问题**：直接能带去和 task_engine/follow/nav/brain/Safety/RC/HMI 谈。
8. **边界图**：大脑无直达 MC 的边；follow/nav 灰盒；唯一 HAL 出口；可选直订用虚线。
9. **明确排除**：`execute_speed_cmd`、10s、mecanum 只作参考；N 的内部 API 不升格为外部合同。
10. **上机边界**：P0/50Hz/WCET/HIL/Q2B 没有被 TBD 掩盖。

**这是你要的“MC 接口负责人版”，不是系统总体设计。**

---

## 2. 补课讲义做对了什么

1. **真的按外行写**：每章“一句话结论 + 生活类比 + Collie 场景 + 常见误解 + 记住这一句”，不是术语堆砌。
2. **12 章覆盖完整**：从“谁是谁”到“接口/Service/Topic/Message”“外部接口 vs 内部 API”“两个指令面”“五个状态”“租约/看门狗”“速度身份证”“唯一 HAL 出口”“50/200/1000”“失败与安全”“你要定什么”。
3. **关键边界讲清了**：
   - 内部算法 API ≠ 外部合同；
   - `execute_speed_cmd` 不能接产品底盘；
   - `Twist` 不是外部字段；
   - TaskState/FollowState/NaviState 不是 MC 合同；
   - 受理 ≠ 完成，零速 ≠ 停稳。
4. **有速查表 + 10 个自测 + 5 个开会问题**，可以直接用。
5. **没有把 T1/N 的数值写成 Collie 事实**；P0/50Hz/HIL 风险保留。

**这本可以直接作为你的“接口会议前读物”。**

---

## 3. 需要修/注意的地方

### 3.1 讲义篇幅偏长

46,505 bytes / 477 行，标称 30–40 分钟，实际更接近 **60–90 分钟**。不是错误，但建议分两次读：

- 第一次：第 1–6 章（谁是谁、接口、Service/Topic、内部 API、两个指令面、五个状态）；
- 第二次：第 7–12 章（租约、速度身份证、HAL、三频率、失败、你要定什么）。

### 3.2 边界文档不要当“已签合同”

它写的是“设计合同/拟签责任”，不是已实现、已联调、已实机。读的时候把 `MC 保证` 当“MC 愿意承诺的目标”，不是“已经做到”。

### 3.3 9 个 TBD 是你接下来的会议清单

重点先谈这五个：

1. `TBD-01/02`：TaskState 映射、task_id/token、取消入口；
2. `TBD-03`：IF-TS-14 物理主入口（executor/ctl vs follow/task_ctrl/navi/set_task）；
3. `TBD-04/05`：速度坐标系/参考点/单位/形态；1000ms 与 500/150ms 的关系；
4. `TBD-06`：source/priority/RC 抢占后 pause/cancel；
5. `TBD-07`：软件急停及时保护链、SystemState/SafetyStatus 时效。

### 3.4 两个小口径提醒

- `I14 mc/common/state` 的 HMI/follow/nav 直订仍待签，讲义里已写“待确认”，不要在会上说成“已支持”。
- `I22 get_current_input_source` 的独立物理绑定待签；查询不授权，这点边界写对了。

**没有发现需要重写架构的硬错误。**

---

## 4. 评分

| 文档 | 维度 | 分数 |
|---|---|---:|
| MC 边界 | 范围/所有权/TBD/会议问题/边界图 | **94/100** |
| 补课讲义 | 可读性/概念准确/例子/自测 | **93/100** |
| 综合 | 作为你审阅和对端讨论的材料 | **94/100** |

---

## 5. 现在是不是该你审阅学习

**是。** 现在不建议再让 GPT 写 `01_MC_MESSAGE_CATALOG.md`。

正确顺序：

1. 你先读 `00_PRIMER_FOR_NON_SOFTWARE.md`（分两次）；
2. 再读 `00_MC_INTERFACE_BOUNDARY.md` 的 §0/§1/§2/§3/§4/§6；
3. 带着 §4 的 9 个 TBD 和 §6 的 8 个问题，去和 task_engine/follow/nav/brain/Safety/RC/HMI 开一次会；
4. 把对端确认结果填回 TBD；
5. 再让 GPT 写 `01_MC_MESSAGE_CATALOG.md` / `02_MC_STATE_AND_FAILURE.md`。

**下一步任务书先不发**；等你的审阅意见和对端确认回来再发，否则字段会建在沙子上。
