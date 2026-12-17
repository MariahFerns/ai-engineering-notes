# More AI judges will not catch broken fixes

A customer of a fictional wallet app gets their UPI refund paid twice. A coding agent writes three versions of a fix, and a scoring model picks one and says done.

But the old duplicate-refund test still fails on that pick.

## Quick diagnosis

| Symptom | Why it happens | Quick fix |
|---|---|---|
| Judge says "looks correct" | It reads the code, it does not run it | Run the test suite |
| Three judges disagree | Disagreement is a weak signal, close to a coin toss | Do not use it as the gate |
| Top fix passes its own new test | The agent wrote that test to match its fix | Run the old tests too |
| Panel adds cost and delay | Every extra judge is another model call | Spend it on one test run |

## How it works

```mermaid
flowchart TD
    A["Agent writes three fixes"] --> B["One strong model ranks them"]
    B --> C["Run real tests on the top fix"]
    C --> D{"Tests pass?"}
    D -->|"Yes"| E["Accept the fix"]
    D -->|"No"| F["Try the next ranked fix"]
    F --> C
```

Rank > test the top one > pass means accept > fail means next one.

## Why more judges do not help

- In one study, a large share of picked fixes still failed the real tests.
- Judges often missed the same broken fixes, so a panel repeats the same blind spot.
- Their disagreement spotted bad fixes only about as well as chance.
- A test run is a fact. A judge's opinion is a guess.

## Building blocks

| Part | What it does | Why it matters |
|---|---|---|
| Candidates | Few fixes from the agent | Gives you a fallback |
| One ranker | Orders the fixes | Saves test time |
| Real test suite | Old tests, not new ones | Catches broken behaviour |
| Fallback loop | Moves to the next fix | Never accepts a failing fix |

## Small build

A script that tries ranked fixes as patch files and keeps the first one that passes.

```python
import subprocess

def tests_pass() -> bool:
    # run the project's own tests, exit code 0 means pass
    return subprocess.run(["pytest", "-q"]).returncode == 0

def pick_fix(ranked_patches: list[str]) -> str | None:
    for patch in ranked_patches:          # best ranked first
        subprocess.run(["git", "apply", patch], check=True)
        if tests_pass():                  # e.g. test_no_duplicate_refund
            return patch                  # accept this one
        # undo the patch before trying the next one
        subprocess.run(["git", "apply", "-R", patch], check=True)
    return None                           # none passed, ask a human

winner = pick_fix(["fix1.patch", "fix2.patch", "fix3.patch"])
print("Accepted:", winner or "nothing, needs human review")
```

- Keep the ranker, but treat its pick as a suggestion.
- Run the full suite, not only the tests the agent wrote.
- If none pass, send it to a person.

## Decisions and trade-offs

| Decision | Why | Trade-off |
|---|---|---|
| One ranker, not a panel | Saves cost, gives order | Ranker can still be wrong |
| Run full suite | Catches side effects | Slower on big projects |
| Human on all failures | No silent bad merge | Needs someone to look |

## When to use it (and when not to)

- Use it when the project already has tests.
- Use it when a wrong fix touches money.
- Skip it when there are no tests. Write one for the bug first.
- Skip it for tiny text edits.

## Checklist

- [ ] Agent makes more than one candidate fix
- [ ] One ranker orders them
- [ ] Real tests run on the top fix
- [ ] Failing fix falls back to the next one
- [ ] If no fix passes, it goes to a person

## My takeaway

A judge can only give an opinion, and a test run gives a fact. So spend the effort on running tests, not on adding judges.
