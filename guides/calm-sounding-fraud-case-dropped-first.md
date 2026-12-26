# AI summaries hide the fraud that sounds calm

A fraud team gets an AI summary of the night's flagged UPI transfers. A transfer to a mule account was called "probably a customer typo", grouped with harmless double payments, and no analyst ever saw it.

## Quick diagnosis

| Symptom | Why it happens | Quick fix |
|---|---|---|
| Alarming cases fill the summary | AI ranks by how worried the words sound | Rank by amount and account risk |
| Odd case vanishes inside a group | Group keeps the first few, not the riskiest | Keep the top risk case per group |
| Nobody knows what was dropped | Only the shown cases are ever reviewed | Sample dropped cases daily |
| Summary looks fine every day | Nothing tests it with known bad cases | Plant fake fraud cases, count catches |

## How it works

```mermaid
flowchart TD
A["Flagged transfers"] --> B["AI groups look-alikes"]
B --> C["Score by money and account risk"]
C --> D["Keep riskiest case per group"]
D --> E["Add random sample of dropped cases"]
E --> F["Analyst queue"]
G["Planted fake fraud cases"] --> A
F --> H["Count how many fakes arrived"]
```

Flag > group > score by risk > keep top per group > add sample > analyst > count fakes

## Why the quiet case loses

- The AI writes a short reason for each case, and calm reasons sound safe.
- Ranking on that tone pushes alarming cases up and calm ones down.
- Grouping then keeps only the first few, so a quiet case inside a big group is gone.
- In one outside test of a single company's monitors, about 800 planted bad actions were run and only 17 reached a person.

## Building blocks

| Part | What it does | Why it matters |
|---|---|---|
| Risk score | Uses amount, new payee, past reports | Ignores the AI's tone |
| Group keeper | Keeps the highest risk per group | Stops the odd one hiding |
| Daily sample | Sends a few dropped cases to a person | Shows what the AI misses |
| Planted cases | Fake fraud mixed into the night's batch | Gives a catch rate you can track |

## Implementation

This code scores by risk, keeps the top case per group, adds a random sample of the rest, and counts planted cases that arrived.

```python
import random

def risk(c):
    # money and account at risk, never the AI's wording
    score = c["amount"] / 1000
    if c["payee_age_days"] < 7:
        score += 20
    return score + 15 * c["payee_reports"]

def pick_for_humans(cases, sample_rate=0.2):
    groups = {}
    for c in cases:
        groups.setdefault(c["group"], []).append(c)
    shown, dropped = [], []
    for g in groups.values():
        g.sort(key=risk, reverse=True)
        shown.append(g[0])          # riskiest of each group
        dropped += g[1:]
    if dropped:
        k = max(1, int(len(dropped) * sample_rate))
        shown += random.sample(dropped, k)
    return shown

def catch_rate(cases, shown):
    planted = [c for c in cases if c["canary"]]
    return sum(c in shown for c in planted), len(planted)
```

- **Input:** each case is a dict with amount, payee_age_days, payee_reports, group and canary.
- **Run:** call `pick_for_humans` after the AI groups cases, before the analyst queue.
- **Track:** log `catch_rate` daily. If planted cases are missing, the summary step is leaking.

## Decisions and trade-offs

| Decision | Why | Trade-off |
|---|---|---|
| Keep one per group | The riskiest case is never hidden | Queue grows a little |
| Random sample of dropped | Catches what the score misses | Analysts read some harmless cases |
| Planted fake cases | Gives a real catch rate | Must be labelled so they never reach customers |

## When to use it (and when not to)

- Use it when an AI summary decides what humans see.
- Use it when look-alike cases get grouped.
- Skip it when humans already see every case.
- Skip the sample when volume is tiny.

## Checklist

- [ ] Ranking uses amount and account risk, not wording
- [ ] Each group keeps its riskiest case
- [ ] A daily sample of dropped cases reaches a person
- [ ] Planted fake cases are mixed into every night's batch
- [ ] Catch rate is logged and reviewed

## My takeaway

The summary is a filter, so it needs its own checks. Look at what the AI left out, not only what it showed.
