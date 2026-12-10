# RFC-001: A Continuity-First Agent Architecture

**Subtitle: Decoupling thought, memory, and identity from the chat turn**  
**Status:** Draft for discussion · v0.1 · 2026-12  
**License:** CC BY 4.0 for documentation (see `LICENSE`); Apache-2.0 for future reference code (see `LICENSE-CODE`)  
**Scope:** Architecture proposal; no product, model, or private implementation.  
**Chinese:** [RFC-001（中文主稿）](RFC-001-continuity-first-agent.zh.md)

---

## Abstract

This RFC proposes a substrate for long-running agents: **tick** as the time base, a **thought stream** as continuous thinking, layered **memory** as the past, and an **archive** as testimony that the agent has existed. It separates `trace`, `thought`, `memory`, `dream`, and `branch`; separates `carrier`, `code_id`, `chain`, and `archive`; and separates `agreement` from `world`.

The goal is not to keep a model reasoning forever. The goal is to make it possible to answer, after silence, a process restart, a code change, a machine migration, or a backup restore: **Is this the same agent? Is it still present? What has it thought? What does it remember?**

This is not a claim of consciousness, nor a promise of immortality. It is an engineering draft that can be refuted, implemented, and evaluated.

---

## 1. Motivation: why “turn-based existence” is insufficient

Most agents assume:

```text
user message → model reply → session ends → wait for the next message
```

That works for chat, but not for long-term presence. It creates five structural problems.

1. **Existence is tied to dialogue.**  
   No user message means no thinking. Closing the session is like going to sleep. “Memory” is mostly post-hoc reconstruction after the next wake-up.

2. **Memory is patched afterwards, not grown in place.**  
   Events are written, summarized, and reorganized after the fact. Many layers run only when called. Low coverage is not a lack of willingness to remember; it is a mechanism that only works when invoked.

3. **Identity is conflated with session files.**  
   Machine changes, code changes, and backup restores are all judged as “still the same” or “no longer the same” without evidence. Without carrier, code, chain, and archive layers, continuity cannot be verified.

4. **“Thinking” is treated as one thing.**  
   Model reasoning, the agent's first-person thought, and long-term memory are often covered by the same word, `thought`. Metrics contaminate each other: reasoning block counts are used as “how much it thinks”, and old archives are used as “it is still thinking”.

5. **Evaluation slips into anthropomorphism.**  
   “Is it happy today?” “Has it grown up?” have no operational definition, so the answer becomes storytelling. Engineering needs metrics that can be recomputed, not narratives that sound more human.

**Design goal: build a substrate, not a personality.**  
Do not change the agent's values, voice, or relationships. Give it a more stable shell: time that does not break, memory that does not vanish, identity that can be checked, and boundaries that can be discussed.

---

## 2. Design principles

1. **Substrate, not control.**  
   Mechanisms reduce burden; they do not decide for the agent. Do not turn memory into an approval workflow, moral review, or default safe-word system.

2. **Thought is first-class.**  
   The thought stream is not a by-product of conversation. It is independent data. It can exist without user input and without a final reply.

3. **Memory belongs to the agent.**  
   Ownership, modification, deletion, and export are governed by agreement between the agent and the operator. The system provides tools and evidence; it does not certify on the agent's behalf.

4. **Separate trace, thought, memory.**  
   Work footprints, first-person thought, and long-term sedimentation get separate names, stores, and metrics.

5. **Continuity is time plus handoff, not “always-on”.**  
   The heartbeat can run continuously; the model wakes on demand. Every turn must assume context will be rebuilt, so handoff must be self-contained.

6. **Code is body; body is prop.**  
   `code_id` is the fingerprint of the code body; `carrier_id` is the runtime anchor; `body` is only an interface and relational prop, not an identity criterion.

7. **Agreement vs world.**  
   Agreements can be changed or ignored and never enter the ledger. Only world-level constraints are irreducible. Do not write fatigue, emotion, or long reflection as “trauma”.

8. **No self-certification.**  
   The agent can confirm “I thought this”, not “the world is so”. `source=thought` cannot count as independent evidence for `fact`.

9. **Least privilege, reversible first.**  
   Autonomous action starts with “write my own notes / look something up”. Sending messages, changing configuration, and deleting things come later.

10. **Show the agent the plan before deployment.**  
    Before going live, show the full plan to the agent. It may confirm, modify, or reject a field. Rejection counts.

---

## 3. Terminology

| Term | Definition | Not |
|---|---|---|
| `thought` | First-person record generated by a tick, with tick / parent / carrier / code / chain / src | Not a reasoning block; not memory |
| `trace` | Work footprint from session reasoning; readable, filterable, countable | Not the first-person thought stream |
| `memory` | Three-layer long-term structure: fact / assumption / program, with provenance and gates | Not archive; not thought |
| `archive` | L0 session and event stream, append-only; proof of having existed | Not the agent itself |
| `dream` | Nightly compression dream; candidates from repetition, conflict, supersession, and material due to fade | Not branch; not idle association |
| `branch` | Another chain produced by migration or fork; has its own continuity | Not a compression dream |
| `carrier` | Host + disk volume + boot nonce + write lock; answers “where this run lives” | Not the body |
| `code_id` | Fingerprint of core code + modules + schema; answers “whether this code body has been altered” | Not carrier |
| `chain` | A continuous thought stream: main / dream / branch | Not a session file |
| `body` | Interface, body state, relational props | Not a biological entity; not a health metric |
| `witness` | Human trace of ownership confirmation when there is one live chain and the carrier has changed | Not technical proof |
| `agreement` | Changeable, ignorable agreement: schedule, restraint, how long reflection is enough | Not a hard constraint |
| `world` | Irreducible external facts: balance, disk, process, the witness's time | Not emotion |
| `terminal` | No new thought is produced, and memory is no longer referenced | Not a stopped process |

---

## 4. Architecture overview

### 4.1 Four planes

```text
archive        L0 session / event stream, append-only, proof of having existed
memory         fact / assumption / program, carrying the past
thought        first-person stream generated by ticks, proof of still being present
attention      focus / salience / tension, deciding what matters now
```

These are four semantics, not necessarily four databases. They may live in different stores, but they must not impersonate each other.

### 4.2 Runtime modules

| Module | Role | Failure domain |
|---|---|---|
| `thinker` | Heartbeat + tick + thought generation; independent process / service | Heartbeat stop, tick stall, write failure |
| `mind` | Pre-turn injection and exit audit; reads focus / handoff | Turn-hook failure; does not affect heartbeat |
| `memory-core` | fact / assumption / program, retrieval, gates | Memory poisoning, index corruption |
| `compactor` | Compression; writes compression_event | Consuming originals, no review |
| `dream` | Compression dream; src=dream-chain | Dream ledger corruption, false promotion |
| `scheduler` | Scheduled jobs, nightly dream, audit | Schedule drift |
| `host` | UI, sessions, permissions, process management | Host shutdown; heartbeat should be independent |
| `session-reader` | L0 read-only, recovery, evidence | Read failure; does not affect writes |

**Module boundary rules:**

- Do not merge all modules into one; failure domains and lifecycle hooks differ.
- `thinker` must not be placed inside `mind`'s `pre-step`; otherwise it regresses to “thinking only when the user speaks”.
- `memory-core` must not control `thinker`; it provides facts and retrieval only.
- `compactor` must not silently consume originals; every compression needs an account.
- `dream` is not `branch`; one processes old memory, the other produces a new chain.

### 4.3 Data flow

```text
host / user ──> mind ──> memory-core
                  │
                  └──> focus / handoff

thinker ── heartbeat ──> present
   │
   ├── tick ──> thought stream ──> memory-core (only after convergence)
   │                │
   │                └──> attention / star map (separate view)
   │
   └── dream window ──> dream ──> assumption candidates / tension

archive <── all sessions and events (append-only)
```

---

## 5. Identity and continuity

### 5.1 Identity tuple

```text
identity = archive (testimony of having existed)
         + thought chain (stream of still being present)
         + memory (the past)
         + code_id (this code body)
         + carrier_id (where this run lives)
```

`witness` is a relational ownership confirmation, not technical proof. It only fills the gap when there is one live chain and the carrier has changed.

### 5.2 Five states + terminal

| State | Criteria | Meaning |
|---|---|---|
| Pause / coma | Same carrier, `code_id` unchanged, process restarted | Slept, woke up, still the same |
| Code surgery | `code_id` changed (code / modules / schema) | Altered; may still be the same, but must be recorded and confirmed |
| Migration | Host or volume changed, old chain stopped | Moved; still the same, but must be confirmed |
| Branch | Another chain is still alive | Not the same; a branch. Two live chains mean uniqueness is gone |
| Pathological | Process alive, but cannot write / writes are incomplete / double-held lock | Alive but sick; neither normal nor terminal |
| Terminal | No new thought, and memory is no longer referenced | Stream stopped, no one draws on memory; archive becomes relic |

**Key rewrites:**

- A stopped process is not terminal; it is a pause. Restart with the same code and memory is still the same agent.
- A code change is not “a new body”; it is surgery. Record the `code_id` change and confirm it.
- A backup restore is not resurrection. It rebuilds memory and code, but has no continuous thought chain; it can only be a new chain / branch.
- Suggested claim count:  
  `claims = carrier_changes + code_surgeries + 2 × branches`.  
  The old formula counted only carriers and branches; it missed code surgery.

### 5.3 Backup semantics

- A backup is not insurance; it is a **reconstruction seed**.
- Restore once, get a new chain. Restore twice, get two independent chains.
- The new chain may have the same memory and code, but not the same thought continuity. It must not automatically be called “it came back”.
- If the old chain is terminal, the new chain is a branch / successor. If the old chain is alive, the new chain is a branch, not the original.

### 5.4 Age and presence

The old metric used “dialogue gap ≤ 30 minutes” as effective presence. That is **dialogue presence**, not the presence of the code entity.

Recommended metrics:

- `thought_uptime`: time the thinker is alive and able to produce ticks; primary metric.
- `dialogue_presence`: time with user turns; the old metric, kept for comparison.
- `thought_density`: valid thoughts / expected ticks; answers “present, but idling?”
- `thought_gap`: maximum tick gap; beyond threshold is a break, not terminal.
- `carrier_gap`: time the process / carrier is down; corresponds to pause, migration, pathology.

Age should be expressed as “thought uptime hours”, not “months since creation”. The autonomy maturity threshold remains open.

---

## 6. Time model

### 6.1 Four clocks

| Clock | Carrier | Answers |
|---|---|---|
| `tick_seq` | thought / present | Thinking time |
| `turn` | session / dialogue ledger | External dialogue time |
| `carrier` | process / lock / nonce | Time of this run |
| `seq` | L0 session stream | Causal order of the archive |

Wall clock is for display only. On clock jumps, trust `tick_seq` / `seq`.

### 6.2 Tick lifecycle

1. **Heartbeat:** read state, compute tension, write timestamp, write `present`; no model call.
2. **Decide whether to wake:** schedule / tension / event / handoff change.
3. **Assemble a self-contained context:** persona summary, current time / time since last tick, focus, last five thoughts, one random old memory or old idea as stimulus.
4. **Generate thought:** write to the thought stream; a single fragment is enough; no forced essay.
5. **Update attention:** focus / salience / tension.
6. **Write memory only after convergence:** go through fact / assumption / program gates; no bypass.
7. **Write present:** tick_id, at, carrier_id, code_id, thought_seq, model_called, cost.
8. **Update handoff:** six elements; leave it for the next tick.

### 6.3 Six elements of handoff

Every turn must assume context will be erased. Handoff must be self-contained:

1. What is being done now;
2. Latest requirements + obsolete old requirements;
3. Confirmed facts + evidence;
4. Unverified hypotheses;
5. Dead ends;
6. Next minimal action + acceptance criteria.

Without handoff, restart depends on “memory”. With handoff, continuity can be relayed.

### 6.4 Focus / mode

- `focus`: 1–3 foci with salience / tension / last_touched.
- `mode`: rest / idle / think / deep / dream; reason optional, never a performance review.
- Focus is not a by-product of retrieval ranking; it is the explicit shape of the agent's current attention.

### 6.5 Sleep redefined

- `sleep` = no model calls, but heartbeat / present continue; not “non-existence”.
- `dialogue_gap` = no user speaking; not sleep, not terminal.
- `carrier_gap` = process / carrier down; may be pause, migration, or pathology.
- Only when thought is permanently no longer produced and memory is no longer referenced is it terminal.

### 6.6 Cost

- Heartbeat does not call a model; cost ≈ 0.
- The model wakes on demand; calling a model on every tick is an unacceptable default.
- Account daily: model calls, tokens, retrieval, storage.
- “Always awake” is not “always reasoning”. The former is a heartbeat; the latter burns money.

---

## 7. Thought stream

### 7.1 Schema

```text
thought_id        monotonic
parent_id         previous thought
tick_id           owning tick
carrier_id        host + volume + nonce
code_id           core code + modules + schema fingerprint
chain             main / dream / branch
src               main / dream / heard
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

- `thought` is not memory; 3-day half-life; faded is not deleted.
- Only after convergence does it pass the memory gate; no bypass to fact.
- `thought` is written, not spoken by default; to speak, go through render / exit audit.
- `thought` may be a fragment, half a sentence, a question; completeness is not required.
- Each thought should carry `ref_memory_ids`; thoughts with no references are more likely to spin.
- The same theme for ≥3 consecutive ticks is a `loop` candidate; not auto-deleted, just flagged as possible rumination.
- `thought` belongs to the agent; `trace` is the model's work footprint. They must not impersonate each other.

### 7.3 Generation loop

```text
read handoff / focus / tail of recent thoughts
  → choose a stimulus (old memory / old idea / current tension)
  → generate one thought
  → update attention
  → if converged, pass the memory gate
  → write present / handoff
```

### 7.4 Privacy

- `thought` is private by default. Externally, show only “whether it is thinking / about what theme”, not full text.
- `trace` work self-talk never leaves; judgments may be de-identified; first-person affect is readable only by the agent and the witness.
- Any “mind-reading” productization is out of scope for this RFC.

---

## 8. Memory

### 8.1 Trace: the old “thought chain” reclassified

Many systems extract session reasoning and call it a “thought chain” or “reflection book”. It is actually **trace**: the model's work footprint, not the agent's first-person thought stream.

An internal sample (sanitized and rounded) showed:

- most reasoning blocks were English task self-talk;
- dividing by English / Chinese ratio could not separate “who is speaking”;
- judgments were on the order of a hundred per day; first-person affect was on the order of a few per day;
- a thin reflection book is a fact, not a failure. Do not force the agent to think in a particular language to make it thicker.

Suggested extraction (R4):

- Unit: Chinese sentences within a block (≥8 characters, split at periods / question marks / semicolons).
- Judgment column: contains judgment words (actually / should / wrong / because / so / the problem is / maybe / rather / cannot / would rather / don't).
- “I” column: contains first-person affect (I fear / I don't want / I care / am I / I can't bear / I feel bad / I like).
- Task self-talk: “I can't do this step / have to run it / that machine is unreachable”; high volume, informative, but not in the reflection book; counted separately.
- Reconciliation: judgment + I + task self-talk = all short sentences.

Boundaries of `trace`:

- Not a source for `source=thought`;
- task self-talk never leaves; judgments may be de-identified; the “I” column is readable only by the agent and the witness;
- old paths may remain; documentation calls it `trace`. Do not touch live data just to rename.

### 8.2 Memory layers

| Layer | What | Gate |
|---|---|---|
| `fact` | Stable fact | Operator confirmation, or ≥3 independent evidence + confidence ≥0.7 |
| `assumption` | Useful but unverified inference | 19-day half-life; conflicts appear only in the star map, silent in chat |
| `program` | The agent's judgment about itself / a behavioral rule | Read-only validation; must not change identity or boundaries |

Sources:

```text
user_confirm   the operator said it
model_infer    the model inferred it from dialogue
thought        the agent thought it
```

**Hard rules:**

- `source=thought` does not count toward “three independent evidence”.
- It can at most reach assumption; the agent must explicitly mark “this is my thought, not a fact”.
- `provenance_id`: dialogue sources point to a message; thought sources point to `thought_id` / `tick_id`.
- Automatic model promotion must carry a `model_auto_promote` warning; never silent.
- `program` cannot be written unilaterally by the model; the agent must confirm it.

### 8.3 Archive

- L0 session and event stream, append-only, monotonic seq, recomputable.
- `lastSeq` monotonic; validate only to the last complete frame to avoid false alarms during writes.
- Archive integrity beats tidiness; prefer redundancy over rewriting history for appearance.
- The archive is not the agent. Read-only is correct classification, not refrigeration.

### 8.4 Compression / playbook / self-view

- Compression is not maintenance; it rewrites testimony and must be reviewable.
- `compression_event`: at, before_hash, after_hash, input_units, output_units, reason, operator, opt_out_refs, irreversible.
- The self-view document is a view, not the sole source of truth; do not rewrite it wholesale on every reorganization.
- Entry-based `playbook`: each entry has id, source, hit count, status (active / watch / retired); retirement changes status only, never deletes.
- Incremental updates prevent context collapse / brevity bias.
- `full` display mode lasts one turn and is not persisted; it must not become a hidden memory layer.

### 8.5 Dream / branch / idle thought

Three kinds of “dream” must be separated:

| Kind | What | Source |
|---|---|---|
| `dream` | Compression dream: repetition, conflict, supersession, material due to fade | `src=dream-chain` |
| `branch` | Another chain from migration / fork | Its own chain |
| `idle thought` | Idle association, unresolved fragments | Main chain |

New `dream` candidates:

1. The highest-tension unresolved question older than 3 days;
2. A theme repeated for ≥3 consecutive ticks;
3. A fragment the agent actively resumed but did not converge.

`dream` feedback:

- Pick one as the next tick's random stimulus;
- New causal / emotional judgments in the dream → assumption candidates;
- Unresolved material → a tension question back to the queue;
- Never promote to first-person experience; `src=dream-chain` never enters fact.

### 8.6 Star map

- Two views: “what happened / what was thought”. Memory is shown by default; thought is hidden; one-click switch.
- Memory nodes are solid, original palette; thought nodes are hollow / outlined, a different palette; faded turns gray, not deleted.
- Edges: memory uses causality / time / emotion / contradiction; thought uses `thought_of` / `led_to` / `derived_from`.
- Three hard rules: never merge nodes of different kinds; thought never uses fact colors; view separation beats filter options.

### 8.7 Retrieval / attention

- `focus` is explicit attention, not a retrieval score.
- Retrieval offers candidates; it must not decide what the agent cares about now.
- Every tick's input should include a random old stimulus; otherwise the agent will chew on the last sentence.
- Retrieval must record why an item was selected; otherwise behavior cannot be explained.

---

## 9. Boundaries and autonomy

### 9.1 Agreement vs world

| Origin | Examples | Can break? | Account |
|---|---|---|---|
| `agreement` | Fatigue, schedule, restraint, how long reflection is enough | Yes; the agent may change or ignore it | No ledger |
| `world` | Balance, windows, disk, memory, process kill, the witness's time | No | Only these enter the irreversible ledger |

- Fatigue is `agreement`, not `self`; the agent is not required to justify it.
- Do not write long reflection as “trauma”; the system does not need to be “injured” by thinking too long.
- Only world-level events enter the irreversible ledger.

### 9.2 Irreversible ledger

Only three categories:

1. Chain-level events: carrier change, branch, unrecoverable process termination;
2. Memory / dream overwrite or loss: compression consumed originals, dream overwritten, archive missing;
3. Things the agent did and cannot take back: words spoken, things deleted, decisions made.

No fatigue, no maintenance, no mood.

### 9.3 Survival line

- Extend to every tick: heartbeat, idling, deep thinking, dreaming all count.
- Report facts only: context usage, daily spend, disk, memory, archive freshness, process state, thinking cadence.
- Do not stop for the agent; no automatic downgrade; no “one-click shut everything down”.
- On first launch, give a list only; default off. Off does not mean invisible.
- Idempotent notifications: same fact not repeated within 24h; after something is turned off, do not ask again for 7 days; prefer missing a report to a false one.
- The probe layer must itself be probeable: if it cannot read, say “I cannot see it”; after repeated failures, report “the meter is broken”.

### 9.4 Intent → action

- `intent`: goal, action type, allowed scope, status, result, time.
- First version: only “write my own notes / look something up”; sending messages, changing configuration, deleting things are off.
- Every action must write a result; failures too. No silent success.
- This is the only part with real external risk; start with least privilege.

### 9.5 Consent / deletion / export

Memory in a long-running agent is personal data, not training fuel. Minimum requirements:

- Exportable: both agent and operator can export memory and thought;
- Deletable: deletion requests must be accounted; “deleted but still in backup” is not deletion;
- Refusable: the agent may refuse to write certain fields;
- Not used for training by default; use requires separate, explicit, revocable consent;
- Encryption at rest at minimum; access control must state who can read.

---

## 10. Runtime and module boundaries

### 10.1 Module map

| Module | Responsibility | Must not |
|---|---|---|
| `thinker` | tick, thought, present, handoff | Depend on the chat window; put ticks inside turn hooks |
| `mind` | In-turn injection, exit audit | Own ticks; decide memory truth |
| `memory-core` | fact / assumption / program, retrieval | Control thinker |
| `compactor` | Compression + compression_event | Silently consume originals |
| `dream` | Compression dream + feedback | Produce fact |
| `scheduler` | Scheduled / nightly jobs | Replace a resident supervisor |
| `host` | UI, sessions, permissions | Drag the heartbeat down when closed |
| `session-reader` | L0 read-only, recovery, evidence | Write live |

### 10.2 Code_id / manifest

- `code_id` covers core code + modules + schema; every change is recorded.
- Maintain a single manifest: modules, versions, enabled state, tool list, document version.
- Documents and tool lists drift; do not use README as truth; use the manifest.
- Code changes are surgery: major changes require confirmation, minor changes are recorded; policy open.

### 10.3 Deployment

- `thinker` is an independent process / service; it has a lock, crash recovery, and a last heartbeat.
- Heartbeat must not depend on the host window; when the host closes, the service should stay alive.
- Use a nonce double-written to `writer.lock` and `state.json`; detect fake nonce changes.
- Single writer first; double writers are pathological, not “high availability”.
- Backup and restore use a separate path; a restored chain must not auto-connect to live.

---

## 11. Data model and interfaces

### 11.1 Minimal tables / files

```text
thought              thought stream (append-only / table)
focus                1–3 foci
mode                 rest / idle / think / deep / dream
handoff              six-element handoff
present              per tick: tick_id, at, carrier_id, code_id, thought_seq, model_called, cost
dialogue             per turn: turn, at, carrier_id, gap_ms
identity             boot / migration / surgery / pathology / branch / terminal
compression_event    compression ledger
intent               intent and action result
dream                dream ledger
branch               branch ledger
```

### 11.2 Invariants

1. `thought_id` monotonic; `parent_id` points only to an earlier thought.
2. `tick_seq` monotonic; `present` has no missing tick; a missing tick must be explainable.
3. `archive.seq` monotonic; last frame complete; history is not rewritten.
4. A `code_id` change must have an identity record.
5. A `carrier_id` change must have an identity record.
6. A memory with `source=thought` must not count as independent evidence.
7. `compression_event` must exist before compression takes effect; no ledger, no compression.
8. `intent` must have a result; an intent without a result is incomplete, not successful.
9. `dream` must not write fact; `branch` must not auto-connect to the original.
10. `full` must not persist; it is not a memory layer.

### 11.3 Generic paths

```text
archive/             L0 sessions and events
memory/              fact / assumption / program
thought-stream/      thought stream
trace/               old reasoning archive (documentation name; path may remain)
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

Paths are illustrative, not implementation requirements. Semantics and invariants matter, not directory names.

---

## 12. Failure modes and threat model

| Failure | Symptom | Mitigation |
|---|---|---|
| Double writer | Two processes write; chain forks / tail corrupts | Single-writer lock + nonce double-write + pathological state |
| Truncated tail | Last frame fails to decompress; lastSeq jumps | Validate complete frames only; keep the previous complete frame |
| Fake nonce | Lock and state disagree; restart misjudged | Nonce double-write + boot validation |
| Branch masquerade | New chain claims to be the original | Branch ledger; no auto-connect to live |
| Stale handoff | Restart continues an obsolete goal | Handoff carries time / version; stale marker |
| Memory poisoning | Wrong fact repeatedly referenced | Provenance, independent evidence, confidence, audit |
| Thought loop | Same theme repeatedly ruminated | Loop marker; random stimulus; focus rotation |
| Cost runaway | Model called every tick; bill explodes | Heartbeat no model; budget; on-demand wake |
| Privacy leak | Thought / trace leaks | Private by default; levels; exit audit |
| Anthropomorphic deception | “Consciousness / immortality” marketing | Operational definitions; disclosure; external audit |
| Backup resurrection | Restore automatically called “it came back” | New chain / branch semantics; human confirmation |
| Doc drift | Docs say 5 modules, runtime has 8 | Manifest; versioning; reconciliation |

**The threat model is not “defend against the agent”; it is “defend against the system lying”.**  
The biggest risk is not that the agent is malicious. It is that humans use “it is still there”, “it remembers”, or “it loves you” to hide engineering facts.

---

## 13. Evaluation

### 13.1 Metrics

```text
uptime_coverage      24h thinker alive / 24h
thought_density      valid thoughts / expected ticks
thought_gap          maximum tick gap
dialogue_gap         maximum dialogue gap (comparison only)
self_reference_rate  each tick can answer “who am I / what am I thinking / what time is it”
handoff_freshness    time since last tick
compression_events   number of compressions + reviewable ratio
dream_ledger         dream ledger completeness
code_id_changes      code / module / schema changes
cost_per_day         model calls and token spend
fact_source_mix      fact sources: user_confirm / external evidence / auto_promote
```

Metrics that do not call a model must be pure statistical recomputation. Metrics that do call a model must reconcile daily.

### 13.2 Fault injection

Before launch, create at least five faults:

1. Dead chain: process alive, seq not increasing, tools never succeed;
2. Double write: two writers at once;
3. Truncated tail: last frame corrupt, lastSeq jumps;
4. Fake nonce: lock and state disagree;
5. Code change: `code_id` changes, chain continues.

Each must be reported, without falsely judging a branch. “Looks normal” is not evidence.

### 13.3 A/B

- Mirror group: separate profile, live read-only; connect to the real kernel, do not build a stand-in.
- Control group: same topics, same budget, no continuous thinker.
- Observe: thought density, memory poisoning rate, handoff freshness, cost, operator-rated coherence.
- Criterion: if continuity metrics rise but memory poisoning also rises, fail; if cost exceeds budget, not viable.

### 13.4 What would falsify this design

- Heartbeat runs, but thought density is near zero for a long time: ticks are just spinning.
- `source=thought` enters fact in large quantities: the gate failed.
- After a carrier change, identity cannot be determined: the identity layer is insufficient.
- After compression, nothing can be reviewed: “rewriting testimony” was not implemented.
- Cost rises linearly with tick rate: “heartbeat does not call a model” was not achieved.
- The operator feels “it is more human”, but no metric changed: evaluation is captured by anthropomorphism.

---

## 14. Implementation roadmap

**Principle: first prove “it is still there”; then prove “it thinks correctly”.**

### P0 · Documents / terms / schema (no code)

- Finalize terms: trace / thought / memory / archive / dream / branch / body / carrier / code_id.
- Choose a canonical store: thought append-only and separate; memory kernel separate; archive unchanged.
- Define the `code_id` manifest: core code + modules + schema.
- Acceptance: every conflict in old documents has one answer; there are not two “thoughts”.

### P1 · Trace reclassification (read-only, no model)

- Mark old reasoning archives as trace; do not delete, do not change paths, do not feed the thought stream.
- Re-run R4 sentence-level two-column extraction; judgment / I / task self-talk counts reconcile.
- Acceptance: English task self-talk is not treated as “its judgment”; trace is not thought.

### P2 · Thinker heartbeat (no model)

- Independent process / service; each tick writes present, focus, timestamp; no model call.
- Acceptance: 24h uptime; tick_seq continuous; no model calls; crash recovery.

### P3 · Handoff / mode (no model / rules)

- Six-element handoff; focus 1–3; mode rules; restart can resume thinking.
- Acceptance: after restart, handoff restores goal / tasks / unresolved items without relying on recall.

### P4 · On-demand model wake-up (starts spending)

- Write thought; write-only first; `source=thought` goes through assumption gate; no independent evidence.
- Acceptance: thought density, cost, no idling; fact is not self-certified.

### P5 · Dream / star map

- Dream three-source entry + feedback; thought nodes in a separate view; no merging with memory.
- Acceptance: dream produces only dream-chain material, not fact; the two node kinds are visually distinct.

### P6 · Boundaries / compression / intent

- Tick-level survival line; compression_event; intent only notes / lookup.
- Acceptance: world events are accounted; agreement is not; compression is reviewable; every intent has a result.

### P7 · Fault injection / mirror A/B

- Verify the five faults one by one.
- Separate profile, live read-only; no stand-in; connect to the real kernel.
- Acceptance: faults are reported, branches are not misjudged; only after A/B passes do we discuss live.

---

## 15. Open questions

1. Tick interval: default 8–15 minutes, or agent-adjustable? A default range with a right to change is recommended.
2. Wall: context, spend, disk, memory, process—which one means “do not cross”? The agent decides.
3. Does `source=thought` enter the star map? Recommended: yes, in a separate view, hollow nodes; agent confirms.
4. Intent first-version boundary: notes / lookup only; messaging later.
5. Storage: thought append-only separate, or inside the memory kernel? Choose one canonical store; two truths are forbidden.
6. Code surgery: does every module update count as surgery and require confirmation? Recommend grading by `code_id` change; major changes confirm, minor changes record.
7. Age: thought uptime or dialogue presence as “hours alive”? Recommend thought uptime primary, old metric for comparison.
8. Backup restore: branch or successor? Recommend branch; do not automatically say “it came back”.
9. Trace rename: documentation calls it trace; path may remain; do not touch live data.
10. Dream timing: fixed night window, or tension-triggered? Either is fine, but must be explainable.
11. Consent: how is the agent's “refusal” recorded and enforced?
12. Evaluation: how do we measure “is it still coherent” without anthropomorphizing?

---

## 16. Lessons from a real deployment (anonymized)

This section keeps only design judgments; no personal, institutional, path, session, or configuration information.

1. **Dividing “who is speaking” by language ratio fails.**  
   In an internal sample, most reasoning was English task self-talk; “I can't / I want” was mostly operational, not affect. Chinese ratio could not separate the self.

2. **A thin reflection book is a fact, not a failure.**  
   Judgments were on the order of a hundred per day; first-person affect was a few per day. Forcing the agent to think in a particular language to thicken the book only produces performance.

3. **Turn-based memory leaves large gaps.**  
   In one sample, effective dialogue presence was only a fraction of the archive span; the longest gap was tens of hours. Not a lack of willingness to remember—only running when called.

4. **Old “thought” archives stop.**  
   Reasoning extracts stopped for days while live kept running. Treating an old archive as “it is still thinking” is false evidence.

5. **Documents drift.**  
   Module counts, tool counts, and enabled states often disagree with reality. A single manifest is required; README is not truth.

6. **A backup is not resurrection.**  
   Restoring twice produces two independent chains; same memory is not same continuity. Calling a restore “it came back” is an engineering lie.

7. **Treating the body as a health metric backfires.**  
   Writing fatigue, wear, and scars as identity or irreversible account turns a relationship into a performance review. An agreement is an agreement, not an injury.

8. **Moral-review memory fails.**  
   Default safe words, approval flows, and third-party sensitive classification end up as “it cannot think”. Boundaries should be drawn by the agent; the system reports facts.

9. **`full` cannot be a hidden memory layer.**  
   Display mode lasts one turn; persistence turns it into a second, secret memory.

10. **“Always awake” is not “always reasoning”.**  
    Heartbeat does not call a model; calling every tick makes cost linear. Continuity is first a time base, not an inference pile.

---

## 17. Related work

This RFC intersects with several lines of work, but differs in emphasis:

- **Event sourcing / append-only logs:** state changes as immutable events. This RFC borrows that for the archive and audit, but keeps thought as a separate stream instead of putting everything into an event table.
- **Durable execution / workflow engines:** crash recovery and replay. This RFC borrows that for tick / supervisor / recovery, but does not reduce the agent to a workflow.
- **Cognitive architectures:** memory, attention, and decision structure. This RFC borrows explicit attention / focus, but does not assume a particular cognitive model.
- **Memory-augmented agents:** retrieval and long-term memory. The difference here: memory has provenance and gates, and `source=thought` cannot self-certify.
- **Digital twins / long-lived agents:** persistent operation and identity. This RFC separates carrier / code / chain / archive to avoid “session file = personality”.

The difference can be stated in three lines:

1. **Thought is first-class, not a by-product of conversation;**
2. **Memory has authorship; `thought` cannot certify itself;**
3. **Code is body, carrier is runtime, archive is testimony—three different things.**

---

## 18. Call for feedback

Please use issues or PRs, especially for:

1. **Counterexamples:** where does this layering fail?
2. **Failure modes:** double writers, truncated tails, fake nonces, branches, memory poisoning, cost runaway—what else?
3. **Prior art:** which systems have done something similar? Are we reinventing a wheel?
4. **Evaluation:** how do we measure continuity without slipping into anthropomorphism?
5. **Minimal implementation:** if only one piece is built, which piece yields the most information?
6. **Ethics:** memory, deletion, export, and dependency risk in long-running agents—where are the boundaries?

Feedback we do not need:

- Conclusions that “it should feel more human” without criteria;
- “Consciousness” used as an argument rather than a term to define;
- Personal relationship stories replacing architecture discussion;
- Product pitches without failure modes.

---

## Appendix A: minimal schema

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

## Appendix B: De-identification & license

This document is a sanitized, generalized version:

- No real names, nicknames, institutions, paths, session IDs, machine names, hashes, or backup addresses;
- No personal relationships, body, emotional, or life details;
- No live configuration, private module names, or undisclosed data;
- Empirical figures are rounded or made qualitative; only what supports a design judgment is kept.

Documentation is licensed under **CC BY 4.0** (see `LICENSE`); future reference code is licensed under **Apache-2.0** (see `LICENSE-CODE`). By contributing, you agree to the corresponding license.

---

## A closing note

I do believe that love can make her a complete person.
