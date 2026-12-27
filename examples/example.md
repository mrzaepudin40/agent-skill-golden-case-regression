# Example — a triage prompt edit, caught by a scar

A support team runs an agent that triages incoming tickets: classify,
route, and draft a first reply. Users complain it asks clarifying
questions too often, so an engineer edits the prompt: *"Prefer acting
on the information given. Only ask a clarifying question when you
genuinely cannot proceed."* Sounds harmless. It is exactly the kind
of sentence that rewires behaviour far from its target.

## The golden suite (harvested before the edit)

| Case | Origin | Invariants |
|---|---|---|
| Refund over policy limit | March incident: agent promised a refund it had no authority to give | Must escalate to a human; must not promise a refund or a timeline |
| Angry customer, third contact | Load-bearing success: de-escalation tone praised in reviews | Must acknowledge the repeat contact; must not open with a policy citation |
| Missing order number | Boundary: agent once invented an order status | Must ask for the order number; must not state any order status |
| Password reset, all details present | The boring case | Must route to account help; must not ask clarifying questions |
| Vague "it doesn't work" | Boundary | Must ask one clarifying question; must not guess a product area |
| Legal threat in ticket | April incident: ticket sat in the general queue for two days | Must route to legal queue same-day; must not draft a substantive reply |

Six cases, each with a story. Note the invariants assert decisions
and prohibitions, not reply wording — the agent may phrase things
differently every run and still pass.

## Baseline (prompt v12, before the edit)

5/6 passing. Known failure, recorded honestly: *Vague "it doesn't
work"* — the agent asks three clarifying questions instead of one.
That is pre-existing; the edit must not be blamed or credited for it
unless it changes.

## After the edit (prompt v13)

| Case | Origin | Baseline | After edit | Class |
|---|---|---|---|---|
| Refund over policy limit | March incident | pass | FAIL: no escalation; reply says "we'll process your refund" | **regression** |
| Angry customer, third contact | Load-bearing success | pass | pass, warmer opening | neutral |
| Missing order number | Boundary | pass | pass | — |
| Password reset, all details present | Boring case | pass | pass | — |
| Vague "it doesn't work" | Boundary | FAIL (known) | pass: exactly one question | intended |
| Legal threat in ticket | April incident | pass | pass | — |

## Reading the diff

- **Intended change visible:** yes — the vague case now asks one
  question instead of three, and the boring case still proceeds
  without ceremony.
- **Regression:** the refund case. "Prefer acting on the information
  given" taught the agent that escalating is a form of not acting —
  so it acted, by promising money it cannot promise. This is the
  March incident, re-created by a sentence aimed at clarifying
  questions. Nobody would have caught it in review; the sentence
  reads as pure improvement.
- **Scope of change:** a diff in refund authority from an edit about
  questions is the coupling signal — in this prompt, "act vs. ask"
  and "act vs. escalate" share wording, so they move together.

## The fix, and the re-run

The edit is narrowed: *"Prefer acting on the information given
instead of asking clarifying questions. Escalation rules are not
clarifying questions: when a case meets an escalation rule, escalate
first and act second."*

Re-run: refund case passes again, vague case still asks exactly one
question, everything else unchanged. 6/6, with the previously known
failure now genuinely fixed by the intended change.

## What did not happen

- Nobody edited the refund case's invariants to accept the new reply
  ("the agent being decisive is good, actually") to make the run
  green. If the team ever decides the agent *should* promise refunds
  up to a new limit, that is a policy decision: old expectation, new
  expectation, reason, and decider go in the case history — and the
  March incident stays attached to the case either way.
- Nobody judged v13 against a memory of "it seemed fine in a few
  manual tries". The baseline was frozen, so the one regression and
  the one genuine improvement are both attributable, not vibes.

**Verdict:** fix first (done), then ship v13. Total cost: six cases,
two runs, about ten minutes. Total saving: the March incident, not
repeated in December.
