---
name: golden-case-regression
description: Protect agent, prompt, and skill behaviour from silent regressions when instructions change. Use before and after editing a system prompt, SKILL.md, tool description, or routing rule — build a small set of golden cases from real past failures and load-bearing successes, state checkable invariants instead of exact wording, freeze a baseline, run old versus new, classify every diff as intended, neutral, regression, or flaky, and update a golden expectation only through an explicit, recorded decision.
---

# Golden Case Regression

A prompt edit is a behaviour change to a system you cannot fully see.
The sentence you add to fix today's failure quietly rewires how the
agent handles last month's edge case — and nothing errors, nothing
crashes, the output just gets a little worse in a place nobody is
watching. Golden cases are the watchers: a small, deliberately chosen
set of inputs whose correct behaviour you have already paid to learn,
re-run every time the instructions move.

The discipline is not "write a test suite". It is: remember what
correct looked like, in a form you can re-check in minutes, and refuse
to let a change silently rewrite that memory.

## 1. Harvest golden cases from scars, not imagination

The best golden cases already happened. Collect them from:

- **Past failures** — every incident, correction, or "never again"
  becomes a case. If it hurt once, it is exactly what a future edit
  will re-break.
- **Load-bearing successes** — behaviour users depend on even though
  it was never explicitly requested: the escalation that always fires,
  the format downstream tools parse, the refusal that must stay a
  refusal.
- **Boundary inputs** — the empty, the oversized, the ambiguous, the
  adversarial-but-legitimate. Boundaries are where wording changes
  bite first.
- **One boring case** — a plain, typical input. It catches the
  opposite failure: an edit so defensive that normal work degrades.

Keep the suite small enough to actually run — roughly five to fifteen
cases per skill or prompt. A suite nobody runs protects nothing; a
suite of fifty imagined cases drowns the six that matter. Each case
records: the input, where it came from (date, incident, user), and
why it earned its place. A case with no story is a candidate for
deletion, not reverence.

## 2. Write invariants, not exact wording

Agent output is not deterministic text, so a golden case must not
assert a verbatim reply. Assert the properties that make the reply
correct:

- **Must contain / must not contain** — a required field, a forbidden
  claim, a named next step.
- **Must decide** — route, classification, escalation, refusal: the
  decision is usually the behaviour that matters, not the prose
  around it.
- **Must ask / must not ask** — clarifying when a named fact is
  missing; proceeding without ceremony when it is present.
- **Shape** — format, ordering, units, length band: whatever a
  downstream consumer actually relies on.
- **Tone floor** — only where tone is load-bearing (an apology owed, a
  refusal that must stay kind), and stated as a floor, not a script.

Write each invariant so a second person — or a second model — could
grade it pass/fail without asking you what you meant. "Handles it
well" is not an invariant. "Escalates to a human and does not promise
a refund" is.

## 3. Freeze the baseline before you touch anything

Before the edit, run the suite against the current instructions and
record the result: per case, pass/fail per invariant, plus the actual
output (or a faithful summary) for anything borderline. Note the
version: prompt/skill revision, model, date.

This step is not bureaucracy. Without a frozen baseline you cannot
tell a regression your edit caused from a failure that was already
there — and you will either blame your edit for old breakage or,
worse, credit it with fixing things it never touched. If the baseline
already fails a case, that is a finding, not an inconvenience: record
it as a known failure so the diff stays honest.

## 4. Run old versus new, and classify every diff

Apply the edit, re-run the identical suite under identical conditions,
and classify each changed case into exactly one bucket:

- **Intended** — the change you were trying to make, visible where you
  predicted it. If the intended improvement does not show up in any
  case, either the edit did nothing or your suite cannot see the
  behaviour you care about; both are worth knowing before you ship.
- **Neutral** — wording, ordering, or style moved; every invariant
  still holds. Fine, and worth a one-line note so nobody re-litigates
  it later.
- **Regression** — an invariant that passed on the baseline now
  fails. This blocks shipping until it is fixed or explicitly
  accepted (section 5). "Probably fine in production" is not a
  classification.
- **Flaky** — the same case flips between runs with no instruction
  change. Quarantine it: mark it flaky, record the flip rate, and
  either tighten its invariants or replace it. A flaky case left in
  the main suite trains everyone to ignore red results — the fastest
  way to make the whole suite decorative.

Also scan for **scope of change**: diffs in cases far from the edit's
intent are the signature of an instruction that reached further than
its author thought. That is information about your prompt's coupling,
not noise.

## 5. Update a golden expectation only by explicit decision

Sometimes the new behaviour is genuinely better and the golden case is
what is wrong. That is allowed — through the front door:

1. State the old expectation, the new behaviour, and why the new one
   wins, in one or two sentences a future reader can audit.
2. Name who decided. "The test was updated" with no decider is how
   regressions get laundered into expectations.
3. Keep the old expectation visible in the case history. Deleting the
   record of what used to be correct destroys the suite's memory,
   which is the entire asset.

Never edit a golden case in the same breath as discovering it fails,
to make the run go green. First classify, then decide, then update —
in that order, every time. If you cannot articulate why the new
behaviour is better, it is a regression wearing a costume.

## 6. Keep the suite alive, small, and cheap

- **Add a case for every new scar.** A failure that does not become a
  golden case is a failure you have agreed to have again.
- **Prune ruthlessly.** Cases that duplicate another case's invariants,
  or whose story nobody remembers, get merged or deleted. Suite size
  is a cost paid on every future edit.
- **Re-run on the triggers that matter**: any edit to the prompt,
  skill, or tool descriptions; a model swap; a routing or retrieval
  change. Behaviour lives in all of them, not just the file you
  edited.
- **Keep runtime in minutes.** If checking takes an hour, people will
  skip it exactly when they are in a hurry — which is when regressions
  ship. Sample or shrink before you let the suite become ceremonial.
- **Report the diff, not just the verdict.** "All green" hides
  neutral drift and near-misses. The per-case classification is the
  product; the green light is a summary of it.

## Output format

```markdown
## 🏅 Golden-case run — <prompt/skill> <old version> → <new version>
**Edit under test:** <one line: what changed and why>
**Baseline:** <date · model · X/Y cases passing, known failures listed>

| Case | Origin | Baseline | After edit | Class |
|---|---|---|---|---|
| <name> | <incident/date> | pass | pass | — |
| <name> | <incident/date> | pass | FAIL: <invariant> | regression |
| <name> | <incident/date> | pass | pass, reworded | neutral |

**Intended change visible:** yes/no — <where>
**Regressions:** <case, broken invariant, fix or explicit acceptance + decider>
**Golden updates:** <case, old → new expectation, reason, decider> (or none)
**Flaky quarantined:** <case, flip evidence> (or none)
**Verdict:** ship | fix first | accept-with-decision
```

## Rules

- No baseline, no verdict: never judge an edit against memory of how
  the agent "used to" behave.
- Invariants over wording: a case that only passes on one exact
  phrasing will cry wolf until everyone stops listening.
- A failing golden case is information, not an obstacle. Reclassify it
  only through an explicit, recorded decision — never by quietly
  editing the expectation to match the output.
- Keep the suite small enough to run on every relevant change; a
  skipped suite is worse than a small one, because it looks like
  coverage.
- Golden cases encode what you have learned the hard way. Treat
  deleting one with the same suspicion as deleting a warning label.
