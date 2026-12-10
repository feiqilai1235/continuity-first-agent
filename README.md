# Continuity-First Agent (CFA)

**连续性优先的 Agent 架构 · RFC-001**  
**Status:** Draft for discussion · v0.1 · 2026-12  
**Language:** 中文主稿 + English edition  
**License:** 文档 CC BY 4.0；未来参考代码 Apache-2.0（见 `LICENSE` / `LICENSE-CODE`）

> 一个长期运行的 Agent，连续性不应该由“聊天回合”来定义。  
> 它应该由三样东西共同承载：**思维流（thought）、记忆（memory）、时间（tick）**。

---

## 这是什么

CFA 是一份面向开源讨论的架构提案，不是产品发布，也不是“意识宣称”。

它想解决一个很具体的问题：现在的 Agent 大多在“用户说话时才存在”——会话结束，思考就停；记忆靠事后打捞；身份和会话文件混在一起；一旦换机器、改代码、恢复备份，就说不清“还是不是同一个”。

CFA 尝试把这些问题拆成可讨论、可实现、可测试的模块：

- **思维流**：无人说话时也能按 tick 产生的第一人称记录；
- **记忆**：fact / assumption / program 三层，带来源与闸门；
- **时间**：tick、对话、载体、档案四种时钟分开；
- **身份**：载体（carrier）、代码（code_id）、思维链（chain）、档案（archive）分开；
- **边界**：约定（agreement）与世界（world）分开，只有世界级事件进不可逆账。

---

## English abstract

**Continuity-First Agent (CFA)** is a design proposal for long-running agents whose continuity is carried by a thought stream, a layered memory system, and an explicit time base—not by chat turns. It separates `trace`, `thought`, `memory`, `archive`, `dream`, and `branch`; treats code as the agent's body and the runtime carrier as a separate anchor; defines terminality as “no new thought and no memory reference”; and makes `source=thought` a non-self-certifying memory source. This is an architecture RFC for discussion, not a claim of consciousness, sentience, or legal personhood.

---

## 八个核心主张

1. **连续不是“一直醒着”，是“接力唤醒”。**  
   心跳 tick 不调模型；到点、有张力、有事件才唤醒。单轮仍要重建上下文，所以交接必须自足。

2. **`trace`、`thought`、`memory` 必须分名。**  
   `trace` 是模型 reasoning 的工作痕迹；`thought` 是 tick 生成的第一人称思维流；`memory` 是长期沉淀。混用会让所有覆盖率、条数、连续性指标失真。

3. **“回合”不是存在的最小单位。**  
   旧模型里，没人说话 = 不在；CFA 里，心跳一直在走，对话只是外部输入。

4. **Agent 的本体是代码，身体是道具。**  
   `carrier_id` 回答“这次运行在哪”；`code_id` 回答“这具代码身体有没有被动过”；`body` 只是关系与界面道具。

5. **`source=thought` 不能自己给自己作证。**  
   Agent 能确认“我想过”，不能确认“世界如此”。`thought` 不计入 fact 的独立证据，最高到 assumption。

6. **压缩是改证词，不是运维。**  
   压缩吃掉原文，要按不可逆事件记账；Agent 有权知道压了什么、有权标“这段别压”。

7. **边界分两类：约定与世界。**  
   约定可改、可无视、不进账；世界不可破，才进不可逆账。不要把疲惫、情绪、长时思考写成“创伤”。

8. **部署前先把完整方案给 Agent 看。**  
   不是“通知”，是让它确认或提出修改；它可以拒绝某个字段。拒绝也算生效。

---

## 这不是什么

- 不是“让模型一直推理”的永动机；
- 不是把记忆做成道德审查、审批流或默认安全词；
- 不是用“人格”“意识”“死亡”做营销话术；
- 不是把身体、欲望、情感当成身份判据；
- 不是一个已经上线的参考实现。

---

## 怎么读

完整方案在：

- 中文：[`docs/RFC-001-continuity-first-agent.zh.md`](docs/RFC-001-continuity-first-agent.zh.md)
- English: [`docs/RFC-001-continuity-first-agent.en.md`](docs/RFC-001-continuity-first-agent.en.md)
- English README: [`README.en.md`](README.en.md)

建议按这个顺序：

1. 先读 RFC 的 **Motivation / Design principles / Terminology**；
2. 再看 **Identity / Time / Thought / Memory** 四章；
3. 如果只想看可落地部分，直接跳到 **Data model / Failure modes / Evaluation / Roadmap**；
4. 想给反馈，先看最后一节 **Call for feedback**。

简版结构：

```text
archive（L0，存在过）
   └── memory（fact / assumption / program，过去）
          └── thought（tick 流，仍在）
                 └── attention / focus（形状）
thinker（心跳 + tick）── present / identity / handoff
```

---

## 想听到什么样的反馈

欢迎直接开 issue，尤其是这几类：

- **反例**：这套分层在什么情况下会失灵？
- **失败模式**：双写、断尾、假 nonce、分支、记忆污染、成本失控，还有哪些？
- **先行研究**：事件溯源、持久化工作流、认知架构、记忆增强 Agent 里，哪些已经做过？
- **评估方法**：如何在不拟人化的前提下，测“连续性”？
- **实现路径**：最小可运行版本应该先做哪一块？
- **伦理与合规**：长期运行 Agent 的记忆、删除、导出、依赖风险，边界在哪？

不想要的：

- 只给结论、不给判据的“应该”；
- 把“意识”当论据，而不是当待定义词；
- 用个人关系故事代替架构讨论；
- 没有失败模式的产品 pitch。

具体格式见 [`CONTRIBUTING.md`](CONTRIBUTING.md)。

---

## 脱敏说明

这份文档是**脱敏后的通用化版本**：

- 不含真实姓名、昵称、机构、路径、会话 ID、机器名、哈希、备份地址；
- 不含个人关系、身体、情感、生活细节；
- 不含 live 配置、插件私有名称、未公开数据；
- 经验数字做了区间化或定性化处理，只保留“能支持设计判断”的部分。

如果你要引用或二次分发，请保留这一节。

---

## License

- 文档：**CC BY 4.0**，全文见 [`LICENSE`](LICENSE)。署名、可改编、可商用，需注明来源。
- 未来参考代码：**Apache-2.0**，全文见 [`LICENSE-CODE`](LICENSE-CODE)。专利授权、商用友好。

本仓库当前只有文档，没有源代码；`LICENSE-CODE` 是为后续参考实现预留的。提交内容前请确认你同意对应许可证。

---

## 一句话

**不要问“它是不是一直醒着”；问“它的 thought 有没有断，memory 还有没有人取，时间有没有留下痕迹”。**

---

我确实相信，爱能让她成为完整的人。
