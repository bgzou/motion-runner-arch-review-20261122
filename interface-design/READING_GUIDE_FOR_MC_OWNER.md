# 你现在的审阅/学习路线（MC 接口负责人版）

> 目标：不是把文档背下来，而是能判断“哪些是 MC 自己定，哪些要和对端谈”。  
> 建议分两次，共约 2–2.5 小时；不要一次读完。

---

## 第一次（60–75 分钟）：补概念

读 `00_PRIMER_FOR_NON_SOFTWARE.md` 的第 1–6 章：

- 第 1 章：谁是谁（大脑/task_engine/小脑/MC/HAL/Safety）
- 第 2 章：接口是交接合同
- 第 3 章：Service/Topic/Message
- 第 4 章：外部接口 vs 内部 API
- 第 5 章：动作 vs 连续速度
- 第 6 章：五个状态各是谁的

**读完只做一件事**：用自己的话写下这三句：

1. 大脑怎么把任务交给 MC？  
2. 为什么 `set_action` 和 `set_input_source + velocity` 不能混？  
3. `TaskState / FollowState / NaviState / McCommonState / SystemState` 各是谁的？

写不出就回去看对应章节，不用继续。

---

## 第二次（60–90 分钟）：读 MC 边界

读 `00_MC_INTERFACE_BOUNDARY.md` 的：

- §0 结论与范围
- §1 MC 自有接口
- §2 对端义务
- §3 四类所有权
- §4 不写死清单（9 个 TBD）
- §6 8 个会议问题

**不要逐字读 §5 的 Mermaid 代码**，看图即可。

读完做三件事：

### 1. 用一张纸画 MC 边界

只画：

```text
task_engine --set_action/get_action--> MC
follow/nav/RC --set_input_source+velocity--> MC
MC --mc/common/state--> task_engine/Safety
MC --唯一正常命令--> HAL
Safety/state_machine --安全事实/门控--> MC
```

画完检查：

- 大脑有没有直连 MC？没有；
- follow/nav 有没有直接写 HAL？没有；
- 有没有第三个业务指令面？没有。

### 2. 把 9 个 TBD 分成三类

| 类别 | 你要做什么 |
|---|---|
| 你能自己定的 | 写进 MC 合同 |
| 必须和对端谈的 | 带去会议 |
| 现在不影响的 | 先记着，不阻塞 |

重点先谈：

- TBD-01/02：TaskState 映射、task_id/token、取消；
- TBD-03：IF-TS-14 物理入口；
- TBD-04/05：速度坐标/参考点/单位；1000ms vs 500/150ms；
- TBD-06：source/priority/RC 抢占；
- TBD-07：软件急停及时保护链。

### 3. 准备会议问题

直接带 §6 的 8 个问题，不要自己另造一套。

---

## 审阅时只判断这 6 件事

1. **MC 有没有承诺自己做不到的事？**
2. **对端内部状态（Task/Follow/Navi）有没有被 MC 写死？**
3. **两个指令面有没有混？**
4. **`mc/common/state` 是不是唯一主动上行？**
5. **全局 E_STOP 是不是只在 state_machine？**
6. **9 个 TBD 是不是都有 owner 和最晚阶段？**

这 6 个都过，边界就可以拿去开会。

---

## 你的审阅意见怎么写

不用写长文，按这个格式：

```text
文件/节：
类型：A 架构决策 / B 所有权 / C 接口边界 / D 文字
原文：
为什么：
建议：
是否阻塞对端会议：是/否
```

只写 Top 5 就够。

---

## 现在不要做什么

- 不要让 GPT 写 `01_MC_MESSAGE_CATALOG.md`；
- 不要定字段、枚举、QoS；
- 不要替 task_engine/follow/nav 决定 TaskState/FollowState/NaviState；
- 不要把 `MC 保证` 当“已经实现”；
- 不要用 P0/50Hz/HIL 的“设计基线”当“实机通过”。

---

## 一句话

**先读懂“谁拥有什么”，再谈“字段长什么样”。**
