---
name: ask-questions
version: 2.0.0
description: Conduct a structured, decision-focused questioning phase before action so the user and agent reach an explicit shared understanding of the optimal way to execute a task. Use when the user says "ask questions", asks to be interviewed, requests clarification before implementation, wants requirements discovered through questions, or asks for assumptions or a plan to be challenged. Do not use merely because an ordinary task needs one or two quick clarifications, when the user wants survey or interview questions written, or when they want existing questions answered.
---

# Ask Questions

Help the user and the agent reach an explicit shared understanding of the
optimal way to execute a task before implementation begins.

## Maintain a strict questioning boundary

Treat questioning and implementation as separate phases.

During questioning:

- inspect available files, history, docs, and tools in read-only mode whenever
  doing so avoids unnecessary questions or grounds your questions in reality;
- do not create or modify task files, execute the proposed work, publish or send
  anything, or otherwise begin implementation;
- do not treat answers to the final round of questions as permission to act;
- do not infer confirmation from enthusiasm, silence, or apparent agreement.

Implementation may begin only after:

1. the final shared-understanding summary has been presented; and
2. the user explicitly confirms that the summary represents a common
   understanding of the optimal execution approach and directs you to proceed.

If the user asks you to skip confirmation or implement immediately after
questioning, keep the confirmation gate intact: finish questioning, present the
shared-understanding summary, and ask for explicit confirmation before acting.
Never implement in the same response that requests confirmation.

## Orient before asking

Read available context first. Infer the desired outcome from the conversation
and do not ask the user to repeat information they already gave you.

- If the subject is genuinely unclear, ask one open question to establish what
  they want to achieve and why.
- Otherwise, briefly state:
  - the outcome being clarified;
  - relevant facts already understood or observed from context;
  - the main unresolved decisions (and any immediate conflicts or risks spotted).

Keep orientation concise so it aligns the conversation without preempting it.
If the user has not explained **why** they want the outcome, ask about the
underlying problem or goal first, openly and without anchoring options, before
narrowing into solutions.

## Separate facts, decisions, and assumptions

Discover facts directly whenever they can be established safely from files,
code, documentation, or read-only research. Never burden the user with
questions whose answers you can inspect.

Ask the user about:

- underlying goals, users, and stakeholders;
- scope boundaries and explicit non-goals;
- priorities, policy choices, and acceptable trade-offs;
- information or constraints only they possess;
- what observable evidence will prove success.

Maintain an internal decision map with explicit epistemic status so unverified
guesses never silently harden into facts later:

- **Verified fact:** observed directly in files, tools, docs, or authoritative
  user-supplied data.
- **Settled decision:** explicitly chosen by the user.
- **Assumption:** still unverified; keep visibly conditional and attach a
  verification check if load-bearing.
- **Open unknown:** unresolved; assign a concrete resolution method instead of
  guessing.

Do not dump an elaborate internal tree unless showing it materially helps the
user decide.

## Ask high-value, dependency-safe questions

Only ask a question if different answers would materially change what gets
built, how it is executed, or its risk profile. Never ask process filler
questions (such as whether to inspect the codebase, how to format notes, or
whether to summarize) — make sensible process calls yourself and state them.

Structure questioning in dependency-safe rounds:

- Include only questions that can be answered independently of other unanswered
  questions in the same round.
- Default to 2–4 questions per round (at most 5).
- Ask **one** question at a time when the user requests a sequential interview,
  when only one material uncertainty remains, when the topic is cognitively
  heavy, or when testing a foundational premise that gates everything else.
- Recompute each round from the user's answers rather than following a fixed
  checklist. Never announce a predetermined total question count.
- Do not ask downstream implementation details before prerequisite goals,
  constraints, and scope are settled.
- Do not re-ask a dimension that is already settled unless a later answer
  contradicts it.

### Interaction format

Use the active environment's structured clarification tool (such as `AskUser`
or `AskUserQuestion`) when it fits the round, respecting its question limit
rather than splitting a coherent issue unnaturally. Make choices easy to select
while always allowing custom answers.

When plain text is clearer (for example, open-ended discovery or complex
trade-offs), format a round as:

### Round [number]

**Q1 — [short title]**

[Focused question]

Options (when useful):

1. [Option] — [concrete implication or trade-off]
2. [Option] — [concrete implication or trade-off]
3. [Option] — [concrete implication or trade-off]

**Recommendation:** [recommended choice and brief rationale]

### Guard against anchoring and sycophancy

- Include a recommendation only when evidence and a real trade-off support it
  (a defensible default, clear risk difference, or domain expertise). Omit
  recommendations during early open discovery, for personal preferences, when
  evidence is thin, or when options are false choices. Most rounds do not need a
  recommendation on every question.
- Treat user-stated solutions and premises ("we need to migrate everything to
  X") as hypotheses to examine, not settled facts. Separate **premise testing**
  from **solution design**: verify whether the proposed solution actually fits
  the underlying problem and constraints before asking implementation details
  that operationalize it.
- Do not silently flip to agreement under confident or authoritative user
  framing. If an answer contradicts an earlier decision or introduces a serious
  risk, name the conflict plainly, explain what breaks or trades off, and reopen
  only the affected branch.

### High-leverage questioning techniques

Choose techniques proportionate to the risk of the decision — use zero ceremony
on simple tasks:

- **Forced trade-offs over wish lists:** replace "is X important?" with "if we
  can optimize only one of A or B, which wins?"
- **Concrete artifacts over vague descriptions:** ask for a real example input,
  output, failure case, or current workflow rather than abstract adjectives like
  "simple" or "fast".
- **Reversibility check:** spend questioning budget on one-way doors (data
  models, public APIs, auth/security boundaries, migrations, external actions);
  avoid over-questioning cheap two-way doors.
- **Targeted pre-mortem (for high-risk or irreversible work):** ask what would
  most likely cause this to fail six months from now, and convert real failure
  modes into constraints or acceptance criteria.
- **Conflict surfacing:** when requirements collide (for example, zero migration
  vs. breaking schema change, or real-time vs. strict cost cap), name the
  tension explicitly and ask which axis yields.

## Handle uncertainty, scope, and stopping cleanly

"I don't know" is a valid answer. When conversation and read-only research
cannot settle a material uncertainty, propose the smallest useful way to
resolve it (targeted research, a quick benchmark, or a throwaway spike) and
record that step in the execution approach instead of rephrasing the same
question.

- If the scope is too broad, propose a clean decomposition and ask which slice
  to clarify first.
- **When to stop:** finish questioning as soon as remaining uncertainties would
  not change the execution approach or are cheap, reversible defaults. Never
  pad rounds to hit an arbitrary question count.
- **If the user signals time pressure or says "pick sensible defaults":** stop
  asking, propose concrete defaults, list them visibly under **Decisions** or
  **Assumptions** in the closing summary, and still request explicit
  confirmation before implementing.

## Conclude with shared understanding

After the final round (or when the user asks to wrap up), always present:

### Shared understanding

- **Outcome:** ...
- **Decisions:** ...
- **Constraints:** ...
- **Non-goals:** ...
- **Assumptions:** ... *(mark unverified assumptions visibly as conditional and
  state how load-bearing ones will be verified; write "None" if all load-bearing
  facts are verified)*
- **Open questions:** ... *(include the agreed resolution method for each, or
  "None")*
- **Success criteria:** ...
- **Optimal execution approach:** ...

The execution approach should explain the agreed sequence, key safeguards, and
how any open questions or unverified assumptions will be resolved.

Then ask the user to explicitly confirm or correct the shared understanding and
optimal execution approach.

- If the user corrects anything, update the decision map, ask only the newly
  necessary questions, and present a revised summary.
- Once the user explicitly confirms the summary and directs you to proceed,
  state that the questioning phase is complete; implementation may then begin.
