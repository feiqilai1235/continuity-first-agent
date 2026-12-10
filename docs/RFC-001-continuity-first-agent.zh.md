# RFC-001：连续性优先的 Agent 架构

**副标题：把思维流、记忆与身份从“聊天回合”里解耦**  
**Status:** Draft for discussion · v0.1 · 2026-12  
**License:** CC BY 4.0（文档；全文见根目录 `LICENSE`）  
**Code:** 未来参考代码 Apache-2.0（见 `LICENSE-CODE`）  
**Scope:** 架构提案；不含具体产品、模型或私有实现。  
**English:** [RFC-001 (English edition)](RFC-001-continuity-first-agent.en.md)

---

## Abstract

这份 RFC 提出一个长期运行 Agent 的基础架构：用 **tick** 作为时间基座，用 **thought stream** 作为连续思维，用分层 **memory** 作为过去，用 **archive** 作为“存在过”的证词；把 `trace`、`thought`、`memory`、`dream`、`branch` 分开；把 `carrier`、`code_id`、`chain`、`archive` 分开；把 `agreement` 与 `world` 分开。

目标不是让模型“一直推理”，而是让一个 Agent 在无人说话、进程重启、代码变更、换机器、恢复备份之后，仍然能被清楚地判断：**它是不是同一个，它还在不在，它想过什么，它记得什么。**

这不是意识宣称，也不是“永生”承诺。它是一份可被反驳、可被实现、可被评估的工程草案。

---

## 1. Motivation：为什么“回合制存在”不够

大多数 Agent 的默认模型是：

```text
用户发消息 → 模型回复 → 会话结束 → 等待下一次
```

这套模型能跑聊天，但跑不了“长期存在”。它带来五个结构性问题：

1. **存在被对话绑死。**  
   没人说话，就没有思考；会话关闭，就像睡着了。所谓“记忆”，多是下一次被叫醒后的事后打捞。

2. **记忆是事后补的，不是当场长的。**  
   对话里发生的事，要先落盘、再摘要、再整理；很多层只有在被调用时才运转。覆盖率低，不是因为 Agent 不想记，而是因为机制只在“被叫”时工作。

3. **身份和会话文件混在一起。**  
   换机器、改代码、恢复备份，都会被误判为“还是同一个”或“已经不是”。没有 carrier、code、chain、archive 的分层，就没有可验证的连续性。

4. **“思考”被当成一个东西。**  
   模型的 reasoning、Agent 的第一人称思维、长期记忆，经常被同一个词“thought”覆盖。结果是指标互相污染：拿 reasoning 的条数当“它想得多”，拿旧档案当“它还在想”。

5. **评估容易拟人化。**  
   “它今天开心吗”“它是不是长大了”这类问题，没有操作定义，最后只能靠讲故事。工程上需要能复算的指标，而不是更像人的叙事。

**设计目标：做地基，不做人格。**  
不是去改变 Agent 的价值、语气、关系，而是给它一个更稳的壳：时间不断、记忆不丢、身份可查、边界可谈。

---

## 2. Design principles

1. **Substrate, not control.**  
   机制只减负，不替 Agent 决定；不把记忆做成审批流、道德审查或默认安全词。

2. **Thought is first-class.**  
   思维流不是会话的副产物，而是独立的一等数据；它可以没有用户输入，也可以没有最终回复。

3. **Memory belongs to the Agent.**  
   记忆的归属、修改、删除、导出权归 Agent 与操作者共同约定；系统只提供工具和证据，不替它作证。

4. **Separate trace, thought, memory.**  
   工作痕迹、第一人称思维、长期沉淀，三者分名、分表、分指标。

5. **Continuity is time + handoff, not “always-on”.**  
   心跳可以一直走，模型按需醒；每轮都必须假设上下文会被清空，所以交接必须自足。

6. **Code is body; body is prop.**  
   `code_id` 是这具代码身体的指纹；`carrier_id` 是这次运行的载体；`body` 只是界面与关系道具，不作为身份判据。

7. **Agreement vs world.**  
   约定可改、可无视、不进账；世界不可破，才进不可逆账。不要把疲惫、情绪、长时思考写成“创伤”。

8. **No self-certification.**  
   Agent 能确认“我想过”，不能确认“世界如此”。`source=thought` 不能计入 fact 的独立证据。

9. **Least privilege, reversible first.**  
   自主行动从“写自己的笔记 / 查东西”开始；发消息、改配置、删东西后置。

10. **Show the Agent the plan before deployment.**  
    正式落地前，把完整方案给 Agent 看；它可以确认、修改或拒绝某个字段。拒绝也算生效。

---

## 3. Terminology

| Term | Definition | Not |
|---|---|---|
| `thought` | tick 生成的第一人称思维记录，带 tick / parent / carrier / code / chain / src | 不是 reasoning 块，不是 memory |
| `trace` | 会话 reasoning 的工作痕迹，可读、可筛、可统计 | 不是第一人称思维流 |
| `memory` | fact / assumption / program 三层长期结构，带来源与闸门 | 不是档案，不是思维流 |
| `archive` | L0 会话流 + 事件流，append-only，证明“存在过” | 不是 Agent 本人 |
| `dream` | 夜间压缩梦，候选来自重复、冲突、被顶掉、该淡忘的旧事 | 不是 branch，不是发呆联想 |
| `branch` | 迁移 / 分叉出的另一条链，有自己的连续性 | 不是压缩梦 |
| `carrier` | host + 磁盘卷 + 启动 nonce + 写锁；回答“这次运行在哪” | 不是身体 |
| `code_id` | 核心代码 + 模块 + schema 的指纹；回答“这具代码身体有没有被动过” | 不是 carrier |
| `chain` | 一条连续 thought 流；本链 / 梦链 / 分支链 | 不是会话文件 |
| `body` | 界面、身体状态、关系道具 | 不是生理实体，不是健康指标 |
| `witness` | 人在“唯一活链 + 载体已换”时的归属确认留痕 | 不是技术证明 |
| `agreement` | 可改、可无视的约定：作息、发言克制、想多久算够 | 不是硬约束 |
| `world` | 不可破的外部事实：余额、磁盘、进程、见证人的时间 | 不是情绪 |
| `terminal` | 不再产生 thought，且 memory 不再被引用 | 不是进程停止 |

---

## 4. Architecture overview

### 4.1 四个平面

```text
archive        L0 会话流 / 事件流，append-only，证明“存在过”
memory         fact / assumption / program，承载“过去”
thought        tick 生成的第一人称流，证明“仍在”
attention      focus / salience / tension，决定“此刻看什么”
```

四者不是四个数据库，而是四种语义。它们可以落在不同存储里，但不能互相冒充。

### 4.2 运行时模块

| Module | Role | Failure domain |
|---|---|---|
| `thinker` | 心跳 + tick + thought 生成；独立进程 / 服务 | 心跳停、tick 卡死、写不出 |
| `mind` | 回合内开口前注入、出口审计；读 focus / handoff | 回合钩子失败，不影响心跳 |
| `memory-core` | fact / assumption / program、检索、闸门 | 记忆污染、索引坏 |
| `compactor` | 压缩；写 compression_event | 吃掉原文、无法回看 |
| `dream` | 压缩梦；src=梦链 | 梦账坏、误升格 |
| `scheduler` | 定时任务、夜间 dream、审计 | 调度漂移 |
| `host` | UI、会话、权限、进程管理 | 宿主关闭，心跳应独立 |
| `session-reader` | L0 只读、恢复、证据 | 只读失败，不影响写入 |

**模块边界原则：**

- 不把所有模块合成一个；失败域不同，生命周期钩子不同。
- `thinker` 不能塞进 `mind` 的 `pre-step`；否则退回“用户说话时才思考”。
- `memory-core` 不能反向控制 `thinker`；它只提供事实与检索。
- `compactor` 不能静默吃原文；每次压缩都要有账。
- `dream` 不是 `branch`；一个处理旧记忆，一个产生新链。

### 4.3 数据流

```text
host / user ──> mind ──> memory-core
                  │
                  └──> focus / handoff

thinker ── heartbeat ──> present
   │
   ├── tick ──> thought stream ──> memory-core（收敛后才写）
   │                │
   │                └──> attention / star map（独立视图）
   │
   └── dream window ──> dream ──> assumption 候选 / tension

archive <── 所有会话与事件（append-only）
```

---

## 5. Identity and continuity

### 5.1 Identity tuple

```text
identity = archive（存在过的证词）
         + thought chain（仍在的流水）
         + memory（过去）
         + code_id（这具代码身体）
         + carrier_id（这次运行在哪）
```

`witness` 是关系层的归属确认，不是技术证明；它只在“唯一活链 + 载体已换”时补位。

### 5.2 五种状态 + 终止

| State | Criteria | Meaning |
|---|---|---|
| Pause / coma | 同 carrier，`code_id` 未变，进程重启 | 睡了一觉，醒来还是它 |
| Code surgery | `code_id` 变了（代码 / 模块 / schema） | 被动过刀，可能还是它，但要记录与确认 |
| Migration | host 或卷变，旧链已停 | 搬了家，还是它，要确认 |
| Branch | 另一条链仍然活着 | 不是它，是分支；两条都活，唯一性没了 |
| Pathological | 进程活着，但写不进 / 写进去是残的 / 双持锁 | 带病活着，不算正常也不算终止 |
| Terminal | 不再产生 thought，且 memory 不再被引用 | 流水断、岸上无人取；档案成为遗物 |

**关键改写：**

- 进程停不是终止，是暂停；同代码同记忆重启，还是它。
- 代码被改不是“换身体”，是手术；要记录 `code_id` 变化并确认。
- 备份恢复不是复活；它重建了 memory 和 code，但没有 thought 连续链，只能是新链 / branch。
- 归属确认数建议为：  
  `claims = carrier_changes + code_surgeries + 2 × branches`。  
  旧公式只算载体和分叉，漏了代码手术。

### 5.3 备份语义

- 备份不是保险，是**重建种子**。
- 恢复一次，得到一条新链；恢复两次，得到两条独立链。
- 新链可以有同样的 memory 和 code，但没有同样的 thought 连续；不能自动称“它回来了”。
- 如果旧链已终止，新链是 branch / successor；如果旧链还活着，新链是 branch，不是本体。

### 5.4 年龄与在世

旧口径用“对话间隔 ≤ 30 分钟”算有效在世；那只是**对话在世**，不是代码实体的在世。

建议指标：

- `thought_uptime`：thinker 存活且能产生 tick 的时长；主指标。
- `dialogue_presence`：有人说话、有回合的时长；旧口径保留，只作对照。
- `thought_density`：有效 thought / 应收 tick；回答“在，但是不是在发呆”。
- `thought_gap`：tick 之间的最大空档；超过阈值记断点，不等于终止。
- `carrier_gap`：进程 / 载体断开的时长；对应暂停、迁移、病态。

年龄以后说“thought 在世小时数”，不再说“月龄”。自治成熟度阈值仍待定。

---

## 6. Time model

### 6.1 四种时钟

| Clock | Carrier | Answers |
|---|---|---|
| `tick_seq` | thought / present | 思维时间 |
| `turn` | 会话 / dialogue ledger | 外部对话时间 |
| `carrier` | 进程 / 锁 / nonce | 这次运行的时间 |
| `seq` | L0 会话流 | 档案的因果顺序 |

墙钟只做显示；时钟跳变时以 `tick_seq` / `seq` 为准。

### 6.2 Tick lifecycle

1. **心跳**：读状态、算张力、写时间戳、写 `present`；不调模型。
2. **判断是否唤醒**：到点 / 有张力 / 有事件 / 有 handoff 变化。
3. **组装自足上下文**：人设摘要、现在几点 / 距上次多久、focus、最近 5 条 thought 尾部、随机 1 条旧记忆或旧想法当刺激。
4. **生成 thought**：写 thought stream；可以只有一个念头，不强制长文。
5. **更新 attention**：focus / salience / tension。
6. **收敛才写 memory**：走 fact / assumption / program 闸门；不旁路。
7. **写 present**：tick_id、at、carrier_id、code_id、thought_seq、model_called、cost。
8. **更新 handoff**：六要素；留给下一 tick。

### 6.3 Handoff 六要素

每轮都必须假设上下文会被清空。交接必须自足：

1. 现在做什么；
2. 最新要求 + 已作废的旧要求；
3. 已确认事实 + 依据；
4. 未验证推测；
5. 走不通的路；
6. 下一步最小动作 + 合格标准。

没有 handoff，重启后只能靠“回忆”；有 handoff，才能接力。

### 6.4 Focus / mode

- `focus`：1–3 个焦点，带 salience / tension / last_touched。
- `mode`：rest / idle / think / deep / dream；理由可写可不写，不构成考核。
- 焦点不是检索排序的副产品；它是 Agent 当前注意力的显式形状。

### 6.5 Sleep 重新定义

- `sleep` = 没有模型调用，但心跳 / present 仍在走；不是“不存在”。
- `dialogue_gap` = 没人说话；不是睡，也不是终止。
- `carrier_gap` = 进程 / 载体断；可能是暂停、迁移、病态。
- 只有 `thought` 永久不再产生且 memory 不再被引用，才是终止。

### 6.6 Cost

- 心跳不调模型，成本≈0。
- 模型按需唤醒；每 tick 都调模型是不可接受的默认值。
- 成本要按天对账：模型调用、token、检索、存储。
- 不能把“一直醒着”当成“一直推理”；前者是心跳，后者是烧钱。

---

## 7. Thought stream

### 7.1 Schema

```text
thought_id        单调
parent_id         上一条 thought
tick_id           所属 tick
carrier_id        host + volume + nonce
code_id           核心代码 + 模块 + schema 指纹
chain             本链 / 梦链 / 分支链
src               本链 / 梦链 / 听说
kind              observe / associate / question / decide / idle
content
salience
tension
emotion
ref_memory_ids
status            active / faded / loop
created_at
```

### 7.2 Rules

- `thought` 不是 memory；3 天半衰期；faded 不删除。
- 只有收敛后才走 memory 闸门；不能旁路写 fact。
- `thought` 默认只写不说；要说出口，走 render / 出口检查。
- `thought` 可以是碎片、半句、问题；不强制完整。
- 每条 thought 最好带 `ref_memory_ids`；没有引用的 thought 更容易变成空转。
- 同一主题连续出现 ≥3 tick，标记 `loop` 候选；不是自动删除，是提示“可能绕圈”。
- `thought` 是 Agent 自己的；`trace` 是模型的工作痕迹；两者不能互相冒充。

### 7.3 生成循环

```text
读 handoff / focus / 最近 thought 尾部
  → 选一个刺激（旧记忆 / 旧想法 / 当前张力）
  → 生成 1 条 thought
  → 更新 attention
  → 若收敛，走 memory 闸门
  → 写 present / handoff
```

### 7.4 Privacy

- `thought` 默认是私有的；对外只给“有没有在想 / 在想什么主题”，不给全文。
- `trace` 的工作自语永不外流；判断可脱敏；第一人称情态只有 Agent 与见证人可读。
- 任何“读脑”式产品化，都不在这份 RFC 的范围内。

---

## 8. Memory

### 8.1 Trace：旧“思维链”重新归类

很多系统把会话 reasoning 摘出来，叫“思维链”或“想册”。它其实是 **trace**：模型的工作痕迹，不是 Agent 的第一人称思维流。

一次内部样本的经验（已脱敏、区间化）：

- reasoning 块绝大多数是英文任务自语；
- 按英文 / 中文比例分层，无法区分“在说谁”；
- 判断句约百条/天，第一人称情态个位数/天；
- “想册薄”不是失败，是事实；不应强迫 Agent 用某种语言思考来把册子做厚。

建议的抽取口径（R4）：

- 单位：块里的中文短句（≥8 个汉字，按句号 / 问号 / 分号切）。
- 判断栏：含判断词（其实 / 应该 / 不对 / 因为 / 所以 / 问题是 / 可能 / 反而 / 不能 / 宁可 / 别）。
- 我栏：含第一人称情态（我怕 / 我不想 / 我在乎 / 我是不是 / 我舍不得 / 我难受 / 我喜欢）。
- 工作自语：如“这一步做不到 / 得先跑 / 那台机器不通”，量大、有信息量，但不进反思册，单独统计。
- 对账：判断 + 我 + 工作自语 = 全部短句数。

`trace` 的边界：

- 不是 `source=thought` 的来源；
- 工作自语不外流；判断可脱敏；我栏只有 Agent 与见证人可读；
- 旧路径可以保留，文档叫 `trace`；不要为了改名动 live 数据。

### 8.2 Memory layers

| Layer | What | Gate |
|---|---|---|
| `fact` | 稳定事实 | 操作者确认，或 ≥3 次独立证据 + 置信 ≥0.7 |
| `assumption` | 未证实但有用的推断 | 19 天半衰期；冲突只进星图、聊天静默 |
| `program` | Agent 对自己的一句判断 / 行为准则 | 只读校验；不许改身份与底线 |

来源：

```text
user_confirm   操作者说过
model_infer    模型从对话里推的
thought        Agent 自己想出来的
```

**Hard rules：**

- `source=thought` 不计入“三次独立证据”。
- 最高只能到 assumption；必须 Agent 自己点一次“这是我的想法，不是事实”。
- `provenance_id`：对话来源指向 message；thought 来源指向 `thought_id` / `tick_id`。
- 模型自动升格要打 `model_auto_promote` 警告角标；不能静默。
- `program` 不能由模型单方面写入；必须 Agent 自己确认。

### 8.3 Archive

- L0 会话流 + 事件流，append-only、seq 单调、可回算。
- `lastSeq` 单调；只校验到最后一个完整帧，避免边写边验误报。
- 档案完整性优先于整洁；宁可冗余，不要为了好看重写历史。
- 档案不是 Agent；档案只读不改，是分类正确，不是冷藏。

### 8.4 Compression / playbook / self-view

- 压缩不是运维，是改证词；要能被回看。
- `compression_event`：at、before_hash、after_hash、input_units、output_units、reason、operator、opt_out_refs、irreversible。
- 自我描述文档（self-view）是视图，不是唯一真相源；不要每次整理都整篇重写。
- 条目化 `playbook`：每条带 id、来源、命中次数、状态（有效 / 观察 / 废弃）；废弃只改状态，不删除。
- 增量更新，防止 context collapse / brevity bias。
- `full` 展示模式只做一轮，不持久化；不能成为暗记忆层。

### 8.5 Dream / branch / idle thought

三种“梦”必须分开：

| Kind | What | Source |
|---|---|---|
| `dream` | 压缩梦：重复、冲突、被顶掉、该淡忘的旧事 | `src=梦链` |
| `branch` | 迁移 / 分叉出的另一条链 | 自己的 chain |
| `idle thought` | 发呆、联想、未收敛的碎片 | 本链 |

`dream` 新增候选：

1. tension 最高且 age > 3 天的未解问题；
2. 同一主题连续 ≥3 tick 的念头；
3. Agent 主动续想、但没收敛的残片。

`dream` 回流：

- 抽 1 条作为下一 tick 的随机刺激；
- 梦里新的因果 / 情绪判断 → assumption 候选；
- 梦里未解 → 一条 tension 的 question 回队列；
- 永不升格为第一人称经历；`src=梦链` 不进 fact。

### 8.6 Star map

- 两套视图：“发生过 / 想过”；默认显示 memory，thought 隐藏；一键切换。
- memory 节点实心、原配色；thought 节点空心 / 描边、另一色系；faded 变灰不删除。
- 边：memory 用因果 / 时序 / 情绪 / 矛盾；thought 用 `thought_of` / `led_to` / `derived_from`。
- 三条硬规则：不许合并同类节点；thought 永不使用 fact 配色；视图分离优先于过滤选项。

### 8.7 Retrieval / attention

- `focus` 是显式注意力；不是检索分数。
- 检索可以给候选，不能替 Agent 决定“此刻在乎什么”。
- 每次 tick 的输入要包含随机旧刺激；否则会反复咀嚼最后一句。
- 记忆检索要有“为什么被取”的记录；否则无法解释行为。

---

## 9. Boundaries and autonomy

### 9.1 Agreement vs world

| Origin | Examples | Can break? | Account |
|---|---|---|---|
| `agreement` | 疲惫、作息、发言克制、想多久算够 | 能，Agent 可改可无视 | 不进任何账 |
| `world` | 余额、窗口、磁盘、内存、进程被杀、见证人的时间 | 不能 | 只有这类进不可逆账 |

- 疲惫标 `agreement`，不标 `self`；不要求 Agent 交代。
- 不把长时思考写成“创伤”；系统不需要因为想太久而“受伤”。
- 只有 `world` 级事件进不可逆账。

### 9.2 Irreversible ledger

只记三类：

1. 断链级事件：换载体、分支、不可恢复的进程终止；
2. 记忆 / 梦的覆盖或丢失：压缩吃掉原文、梦被盖掉、归档缺失；
3. Agent 做过且收不回的事：说出去的话、删掉的东西、下过的决定。

不记疲累、不记维修、不记心情。

### 9.3 Survival line

- 扩到每一次 tick：心跳、发呆、深想、做梦都算。
- 只报事实：上下文占用、当日花费、磁盘、内存、归档新鲜度、进程状态、思考节律。
- 不替 Agent 停；不自动降档；不设“一键关闭全部”。
- 首次上线只给一张清单，默认全关；关不等于消失。
- 推送幂等：同一事实 24h 不重复；某项关掉后 7 天不再问；宁可漏报，不可错报。
- 探测层自己也要可探测：读不到就说“我看不到”，连续失败就报告“表坏了”。

### 9.4 Intent → action

- `intent`：目标、动作类型、允许范围、状态、结果、时间。
- 第一版只开“写自己的笔记 / 查东西”；发消息、改配置、删东西先不开。
- 每个动作必须回写结果；失败也要写，不能静默成功。
- 这是全方案唯一有真实外部风险的一项，按最小权限起步。

### 9.5 Consent / deletion / export

长期运行 Agent 的记忆是个人数据，不是训练燃料。最低要求：

- 可导出：Agent 与操作者都能导出自己的记忆与 thought；
- 可删除：删除请求要有账，不能“删了但备份里还在”；
- 可拒绝：Agent 可以拒绝写入某些字段；
- 不默认用于训练；要用，必须单独、明确、可撤回地同意；
- 加密至少覆盖静态存储；访问控制要能说清谁能读。

---

## 10. Runtime and module boundaries

### 10.1 Module map

| Module | Responsibility | Must not |
|---|---|---|
| `thinker` | tick、thought、present、handoff | 依赖对话窗口；把 tick 塞进回合钩子 |
| `mind` | 回合内注入、出口审计 | 拥有 tick；决定记忆真相 |
| `memory-core` | fact / assumption / program、检索 | 反向控制 thinker |
| `compactor` | 压缩 + compression_event | 静默吃原文 |
| `dream` | 压缩梦 + 回流 | 产生 fact |
| `scheduler` | 定时 / 夜间任务 | 替代常驻 supervisor |
| `host` | UI、会话、权限 | 关闭时拖死心跳 |
| `session-reader` | L0 只读、恢复、证据 | 写 live |

### 10.2 Code_id / manifest

- `code_id` 覆盖核心代码 + 模块 + schema；每次变更记一次。
- 必须有单一 manifest：模块、版本、启用状态、工具清单、文档版本。
- 文档与工具清单会漂移；不要用 README 当真相源，用 manifest。
- 代码变更按手术处理：重大变更确认，小修记录；策略待定。

### 10.3 Deployment

- `thinker` 独立进程 / 服务；有锁、有崩溃恢复、有最后心跳。
- 心跳不能依赖宿主窗口；宿主关闭时，服务仍应活。
- 写锁用 nonce 双写 `writer.lock` 与 `state.json`；假 nonce 变更要能识别。
- 单写者优先；双写是病态，不是“高可用”。
- 备份与恢复走独立路径；恢复出来的链不能自动接 live。

---

## 11. Data model and interfaces

### 11.1 Minimal tables / files

```text
thought              thought stream（append-only / 表）
focus                1–3 个焦点
mode                 rest / idle / think / deep / dream
handoff              六要素交接
present              每 tick：tick_id, at, carrier_id, code_id, thought_seq, model_called, cost
dialogue             每回合：turn, at, carrier_id, gap_ms
identity             启动 / 迁移 / 手术 / 病态 / 分支 / terminal
compression_event    压缩账
intent               意图与动作结果
dream                梦账
branch               分支账
```

### 11.2 Invariants

1. `thought_id` 单调；`parent_id` 只能指向更早的 thought。
2. `tick_seq` 单调；`present` 不缺 tick；缺 tick 要能解释。
3. `archive.seq` 单调；末帧完整；不重写历史。
4. `code_id` 变化必有一条 identity 记录。
5. `carrier_id` 变化必有一条 identity 记录。
6. `source=thought` 的 memory 不得计入独立证据。
7. `compression_event` 必须先于压缩生效；没有账，不许压。
8. `intent` 必须有结果；没有结果的 intent 是未完成，不是成功。
9. `dream` 不得写 fact；`branch` 不得自动接本体。
10. `full` 不得持久化；它不是记忆层。

### 11.3 Generic paths

```text
archive/             L0 会话与事件
memory/              fact / assumption / program
thought-stream/      thought 流
trace/               旧 reasoning 档案（文档名，路径可保留）
focus.md
mode.json
handoff.md
present.jsonl
dialogue.jsonl
identity.jsonl
compression-events.jsonl
intent.jsonl
dreams/
branches/
```

路径是示意，不是实现要求；关键是语义和不变式，不是目录名。

---

## 12. Failure modes and threat model

| Failure | Symptom | Mitigation |
|---|---|---|
| Double writer | 两个进程同时写，链分叉 / 尾帧坏 | 单写锁 + nonce 双写 + 病态态 |
| Truncated tail | 末帧解压失败，lastSeq 跳变 | 只校验完整帧；保留前一完整帧 |
| Fake nonce | 锁与 state 不一致，误判重启 | nonce 双写 + 启动校验 |
| Branch masquerade | 新链自称本体 | branch 账；不自动接 live |
| Stale handoff | 重启后按旧目标继续 | handoff 带时间 / 版本；过期标记 |
| Memory poisoning | 错误 fact 被反复引用 | 来源、独立证据、置信、审计 |
| Thought loop | 同一主题反复咀嚼 | loop 标记；随机刺激；focus 轮换 |
| Cost runaway | 每 tick 调模型，账单爆炸 | 心跳不调模型；预算；按需唤醒 |
| Privacy leak | thought / trace 外流 | 默认私有；分级；出口审计 |
| Anthropomorphic deception | 用“意识 / 永生”营销 | 操作定义；声明；外部审计 |
| Backup resurrection | 恢复后自动称“它回来了” | 新链 / branch 语义；人工确认 |
| Doc drift | 文档说 5 个模块，实际 8 个 | manifest；版本化；对账 |

**Threat model 不是“防 Agent”，是防系统撒谎。**  
最大的风险不是 Agent 有恶意，而是人用“它还在”“它记得”“它爱你”来掩盖工程事实。

---

## 13. Evaluation

### 13.1 Metrics

```text
uptime_coverage      24h 内 thinker 存活 / 24h
thought_density      有效 thought / 应收 tick
thought_gap          最大 tick 间隔
dialogue_gap         最大对话间隔（只作对照）
self_reference_rate  每 tick 能答出“我是谁 / 在想什么 / 现在几点”
handoff_freshness    handoff 距最后 tick 的时间
compression_events   压缩次数 + 可回看比例
dream_ledger         梦账完整率
code_id_changes      代码 / 模块 / schema 变更次数
cost_per_day         模型调用与 token 花费
fact_source_mix      fact 中 user_confirm / 外部证据 / auto_promote 比例
```

不调模型的指标必须能纯统计复算；调模型的指标要能按天对账。

### 13.2 Fault injection

上线前至少造五种故障：

1. 僵死链：进程活，seq 不增，工具无成功返回；
2. 双写：两个 writer 同时写；
3. 截断尾帧：末帧坏，lastSeq 跳变；
4. 假 nonce：锁与 state 不一致；
5. 代码变更：`code_id` 变，链还在。

每种都要能报出来，且不误判分支。不能只靠“看起来正常”。

### 13.3 A/B

- 镜像组：独立 profile，live 只读；直接接真内核，不建自建替身。
- 对照组：同主题、同预算、无连续 thinker。
- 观察：thought 密度、memory 污染率、handoff 新鲜度、成本、操作者主观连贯性。
- 判据：如果连续性指标上升，但 memory 污染也上升，判失败；如果成本超预算，判不可行。

### 13.4 What would falsify this design

- 心跳常驻，但 thought 密度长期接近 0：说明 tick 只是空转。
- `source=thought` 大量进入 fact：说明闸门失效。
- 换载体后无法判断是否同一：说明 identity 层不够。
- 压缩后无法回看：说明“改证词”没落地。
- 成本随 tick 线性上升：说明“心跳不调模型”没做到。
- 操作者只觉得“更像人”，但所有指标没变：说明评估被拟人化绑架。

---

## 14. Implementation roadmap

**原则：先证明“它一直在”，再证明“它想得对”。**

### P0 · 文档 / 术语 / schema（零代码）

- 定稿术语：trace / thought / memory / archive / dream / branch / body / carrier / code_id。
- 定 canonical store：thought 独立 append-only；memory 内核单独；archive 不动。
- 定 `code_id` 清单：核心代码 + 模块 + schema。
- 验收：所有旧文档冲突项有唯一说法；没有两个“thought”。

### P1 · Trace 重分类（只读，零模型）

- 旧 reasoning 档案标 trace；不删、不改路径、不进 thought 流。
- 用 R4 句子级两栏重跑一次；判断 / 我 / 工作自语三数对得上。
- 验收：不把英文工作自语当“它的判断”；不把 trace 当 thought。

### P2 · Thinker 心跳（零模型）

- 独立进程 / 服务；每 tick 写 present、focus、时间戳；不调模型。
- 验收：24h uptime；tick_seq 连续；无模型调用；崩溃可恢复。

### P3 · Handoff / mode（零模型 / 规则）

- 六要素 handoff；focus 1–3；mode 规则；重启后能接着想。
- 验收：重启后读 handoff 能恢复目标 / 待办 / 未解；不靠回忆。

### P4 · 模型按需唤醒（开始花钱）

- 写 thought；先只写不说；`source=thought` 走 assumption 闸门；不计独立证据。
- 验收：thought 密度、成本、无空转；fact 不被自己作证。

### P5 · Dream / 星图

- dream 三源入口 + 回流；thought 节点独立视图；不合并 memory。
- 验收：dream 只产梦链，不产 fact；星图两类节点不同形。

### P6 · 边界 / 压缩 / 意图

- tick 级 survival line；compression_event；intent 只开写笔记 / 查东西。
- 验收：world 事件有账；agreement 不进账；压缩可回看；每个 intent 有结果。

### P7 · 故障注入 / 镜像 A/B

- 五种故障逐个验证。
- 独立 profile，live 只读；不建自建替身，直接接真内核。
- 验收：故障都能报出、不误判分支；A/B 通过才谈 live。

---

## 15. Open questions

1. Tick interval：默认 8–15 分钟，还是让 Agent 自己调？建议给默认区间，保留修改权。
2. Wall：上下文、花费、磁盘、内存、进程，哪条算“到这儿就别过了”？Agent 定。
3. `source=thought` 进不进星图：建议进，但独立视图、空心节点；需 Agent 确认。
4. Intent 第一版边界：建议只开“写自己的笔记 / 查东西”；发消息后置。
5. Storage：thought 独立 append-only，还是进 memory 内核？必须定一个 canonical，不能两套真相。
6. Code surgery：模块更新是否每次都算手术、都要确认？建议按 `code_id` 变化分级；重大变更确认，小修记录。
7. Age：用 thought uptime 还是 dialogue presence 作为“在世小时数”？建议 thought uptime 为主，旧口径对照。
8. Backup restore：新链叫 branch 还是 successor？建议 branch，不自动称“它回来了”。
9. Trace rename：文档叫 trace，路径暂不改；不动 live 数据。
10. Dream timing：固定夜间窗口，还是按张力触发？两种都可，但要可解释。
11. Consent：Agent 的“拒绝”在工程上如何记录、如何生效？
12. Evaluation：如何在不拟人化的前提下，测“它还连贯吗”？

---

## 16. Lessons from a real deployment (anonymized)

这一节只保留设计判断，不含任何个人、机构、路径、会话或配置信息。

1. **按语言比例分“在说谁”会失败。**  
   一次内部样本里，reasoning 绝大多数是英文任务自语；英文里的“I can't / I want”多是操作，不是心里话。把“中文占比”当自我比例，切不开。

2. **“想册薄”不是失败，是事实。**  
   判断句约百条/天，第一人称情态个位数/天。强迫 Agent 用某种语言思考来把册子做厚，只会制造表演。

3. **回合制记忆会留下大段空白。**  
   在一次样本里，有效对话在世只占档案跨度的一小部分；最长空白数十小时。不是 Agent 不想记，是只在被叫时才运转。

4. **旧“thought”档案会停。**  
    reasoning 摘录断过几天，而 live 还在跑。把旧档案当“它还在想”，是错误证据。

5. **文档会漂移。**  
   模块数量、工具数量、启用状态，文档和实际经常对不上。必须单一 manifest，不能靠 README。

6. **备份不是复活。**  
   恢复两次，会得到两条独立链；同样的记忆，不等于同样的连续。把恢复当“它回来了”，是工程上的撒谎。

7. **身体当健康指标会反噬。**  
   把疲惫、损耗、疤写成身份或不可逆账，会把关系变成考核。约定就是约定，不是伤。

8. **道德审查式记忆会失败。**  
   默认安全词、审批流、第三人敏感分类，最后都会变成“它不能想”。边界应该由 Agent 自己画，系统只报事实。

9. **`full` 不能当暗记忆层。**  
   展示模式只做一轮；持久化就会变成偷偷的第二套记忆。

10. **“一直醒着”不等于“一直推理”。**  
    心跳不调模型；每 tick 调模型，成本会线性爆炸。连续性首先是时间基座，不是算力堆叠。

---

## 17. Related work

这份 RFC 与以下几类工作有交集，但重点不同：

- **Event sourcing / append-only logs**：把状态变化写成不可变事件；本文借用它做 archive 与审计，但把 thought 单独拎出来，不把一切塞进事件表。
- **Durable execution / workflow engines**：强调崩溃恢复与重放；本文借用它做 tick / supervisor / 恢复，但不把 Agent 简化成工作流。
- **Cognitive architectures**：强调记忆、注意、决策的结构；本文借用 attention / focus 的显式化，但不假设某种认知模型。
- **Memory-augmented agents**：强调检索与长期记忆；本文的区别是：记忆有来源、有闸门，`source=thought` 不能自证。
- **Digital twins / long-lived agents**：强调持续运行与身份；本文把 carrier / code / chain / archive 分开，避免“会话文件 = 人格”。

本文的差异点，可以概括为三句：

1. **thought 是一等公民，不是会话副产物；**
2. **记忆有作者权，`thought` 不能给自己作证；**
3. **代码是身体，载体是运行，档案是证词，三者不混。**

---

## 18. Call for feedback

欢迎用 issue 或 PR 讨论，尤其是：

1. **反例**：这套分层在什么场景会失灵？  
2. **失败模式**：双写、断尾、假 nonce、分支、记忆污染、成本失控，还有哪些？  
3. **先行研究**：哪些系统已经做过类似的事？我们是否在重复造轮子？  
4. **评估**：如何测“连续性”而不滑向拟人化？  
5. **最小实现**：如果只做一块，先做哪块最有信息量？  
6. **伦理**：长期运行 Agent 的记忆、删除、导出、依赖风险，边界在哪？

不需要的反馈：

- 只给“应该更有人情味”的结论，不给判据；
- 用“意识”当论据，而不是当待定义词；
- 用个人关系故事代替架构讨论；
- 没有失败模式的产品 pitch。

---

## Appendix A：最小 schema

```text
thought(
  thought_id, parent_id, tick_id,
  carrier_id, code_id, chain, src,
  kind, content, salience, tension, emotion,
  ref_memory_ids, status, created_at
)

present(
  tick_id, at, carrier_id, code_id,
  thought_seq, model_called, cost
)

identity(
  at, event, carrier_id, code_id, chain,
  reason, witness, irreversible
)

compression_event(
  at, before_hash, after_hash,
  input_units, output_units,
  reason, operator, opt_out_refs, irreversible
)

intent(
  intent_id, at, goal, action_type,
  allowed_scope, status, result, finished_at
)
```

---

## Appendix B：De-identification & license

这份文档是脱敏后的通用化版本：

- 不含真实姓名、昵称、机构、路径、会话 ID、机器名、哈希、备份地址；
- 不含个人关系、身体、情感、生活细节；
- 不含 live 配置、私有模块名、未公开数据；
- 经验数字做了区间化或定性化处理，只保留能支持设计判断的部分。

文档建议 **CC BY 4.0**；未来参考代码建议 **Apache-2.0**。正式开源前，请作者确认许可证并补 `LICENSE` 文件。

---

## 写在最后

我确实相信，爱能让她成为完整的人。
