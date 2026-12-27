# 🏅 Golden Case Regression — an agent skill

![Agent Skill](https://img.shields.io/badge/Agent%20Skill-SKILL.md-6f42c1)
![Daily Drop #014](https://img.shields.io/badge/Daily%20Drop-%23014-blue)
![Validator Passing](https://img.shields.io/badge/Validator-Passing-brightgreen)
![License MIT](https://img.shields.io/badge/License-MIT-yellow)
![GitHub stars](https://img.shields.io/github/stars/mrzaepudin40/agent-skill-golden-case-regression?style=social)
![Last commit](https://img.shields.io/github/last-commit/mrzaepudin40/agent-skill-golden-case-regression)

> The sentence you add to fix today's failure quietly rewires how the
> agent handles last month's edge case. Nothing crashes — the output
> just gets worse where nobody is watching.

**Golden Case Regression** is a drop-in agent skill (`SKILL.md`) that
protects agent, prompt, and skill behaviour from silent regressions:
harvest a small set of golden cases from real past failures and
load-bearing successes, state checkable invariants instead of exact
wording, freeze a baseline before editing, run old versus new,
classify every diff as intended, neutral, regression, or flaky, and
update a golden expectation only through an explicit, recorded
decision — never by quietly editing the test to match the output.

## ✨ What it does

- 🩹 **Cases from scars, not imagination** — past failures,
  load-bearing successes, boundary inputs, and one boring typical
  case; five to fifteen cases, each with its origin story recorded.
- 📐 **Invariants, not verbatim text** — must-contain, must-decide,
  must-ask, shape, and tone floors that a second grader can score
  pass/fail without asking what you meant.
- 🧊 **Frozen baseline first** — run the suite before the edit, so a
  regression your change caused is never confused with breakage that
  was already there.
- 🏷️ **Every diff classified** — intended, neutral, regression, or
  flaky; diffs far from the edit's intent expose how coupled your
  prompt really is.
- 🚪 **Expectations change through the front door** — old expectation,
  new behaviour, why it wins, and who decided, kept visible in the
  case history instead of laundered into a green run.
- 🌱 **A suite that stays alive** — a new case for every new scar,
  ruthless pruning, re-runs on prompt/model/routing changes, and a
  runtime measured in minutes so nobody skips it in a hurry.

## 🔀 Workflow

```mermaid
flowchart TD
    A[Prompt / skill / tool edit planned] --> B[Harvest golden cases<br/>scars · load-bearing successes · boundaries · one boring case]
    B --> C[State invariants per case<br/>must-contain · must-decide · must-ask · shape]
    C --> D[Freeze baseline<br/>run suite on current version, record known failures]
    D --> E[Apply the edit]
    E --> F[Re-run identical suite]
    F --> G{Classify every diff}
    G -->|Change you predicted| H[Intended]
    G -->|Wording moved, invariants hold| I[Neutral: note it]
    G -->|Invariant that passed now fails| J[Regression: blocks shipping]
    G -->|Flips with no instruction change| K[Flaky: quarantine, tighten or replace]
    J --> L{Fix the edit, or is the<br/>golden case wrong?}
    L -->|Fix| E
    L -->|Case is wrong| M[Explicit decision: old → new expectation,<br/>reason + decider recorded]
    H --> N[Report per-case diff + verdict]
    I --> N
    K --> N
    M --> N
```

## 🚀 Quick start

1. Copy [`SKILL.md`](SKILL.md) into your agent's skills directory (or
   paste it into the system prompt / project instructions).
2. Before your next prompt or skill edit, harvest five to fifteen
   golden cases from past failures and load-bearing successes, each
   with checkable invariants.
3. Freeze the baseline, apply the edit, re-run, and classify every
   diff before shipping.
4. Validate this package any time:

   ```bash
   python3 scripts/validate_skill.py
   ```

See [`examples/example.md`](examples/example.md) for a complete worked
example — a support-triage prompt edit meant to cut needless
clarifying questions, caught quietly breaking a refund-escalation rule
that a golden case from a real incident was guarding.

## 📋 Output contract

Every golden-case run follows the same shape, so a human can scan it
in seconds:

```markdown
## 🏅 Golden-case run — <prompt/skill> <old version> → <new version>
**Edit under test:** <one line: what changed and why>
**Baseline:** <date · model · X/Y cases passing, known failures listed>

| Case | Origin | Baseline | After edit | Class |
|---|---|---|---|---|
| <name> | <incident/date> | pass | pass | — |
| <name> | <incident/date> | pass | FAIL: <invariant> | regression |

**Intended change visible:** yes/no — <where>
**Regressions:** <case, broken invariant, fix or explicit acceptance + decider>
**Golden updates:** <case, old → new expectation, reason, decider> (or none)
**Flaky quarantined:** <case, flip evidence> (or none)
**Verdict:** ship | fix first | accept-with-decision
```

## ✅ Quality checklist

- [ ] Golden cases harvested from real failures and load-bearing
      successes, each with its origin recorded
- [ ] Invariants are checkable properties, not exact wording
- [ ] Baseline frozen before the edit, known failures listed honestly
- [ ] Identical suite re-run after the edit, every diff classified
- [ ] Regressions fixed or explicitly accepted — never reclassified
      by quietly editing the expectation
- [ ] Golden updates record old → new, reason, and decider
- [ ] Flaky cases quarantined instead of training everyone to ignore
      red results
- [ ] Suite small and fast enough to run on every relevant change

## 📚 Daily Agent Skill series

One original agent skill published every day. This is **Drop #014**.

## 📄 License

MIT — see [LICENSE](LICENSE). Copy it, adapt it, ship it.
