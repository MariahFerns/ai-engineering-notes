# Hide some test cases from your coding agent

When one agent writes the code and can read every test, it can quietly shape the code to those tests. My example is a fictional UPI refund feature for a small merchant app, where a few scenarios stay hidden from the builder.

## Quick diagnosis

| Symptom | Why it happens | Quick fix |
|---|---|---|
| All tests pass, refund still breaks for users | Builder wrote code to match visible tests | Keep a private set of scenarios |
| Partial refund after a chargeback is wrong | No ticket ever mentioned it | Write hidden scenarios from the product document |
| Order paid in two parts refunds twice | Tests only used one payment per order | Add a hidden two part payment scenario |
| Builder "finds" the private tests | It can grep or git diff the folder | Block those calls with a hook |

## How it works

```mermaid
flowchart TD
    A["Product document"] --> B["Hidden scenarios in one folder"]
    C["Tickets"] --> D["Builder agent writes refund code"]
    D --> E["Hook blocks any call naming the folder"]
    D --> F["Verifier agent runs hidden scenarios"]
    B --> F
    F --> G["Pass or fail plus what a user would see"]
    G --> D
    G --> H["New bug found: add a new hidden scenario"]
```

Product document > hidden scenarios > verifier runs them > builder only hears pass or fail > each missed bug adds a scenario.

## Building blocks

| Part | What it does | Why it matters |
|---|---|---|
| Hidden folder | Holds scenarios like "partial refund after chargeback" | One place is easy to guard |
| Hook | Refuses builder calls that touch the folder | Rules in a prompt can be ignored, a hook cannot |
| Verifier agent | Runs the scenarios | Only it ever sees them |
| Reply format | Pass or fail plus what a user would see | The reply must not leak scenario text |
| Leak log | Records any reply that repeats scenario text | Shows when the wall has a hole |

## Implementation

This hook runs before every builder tool call and blocks any call that mentions the hidden folder. Search and git commands are caught only when they name the folder.

```python
# hooks/guard_hidden.py  (PreToolUse hook for the builder agent)
import json, sys

HIDDEN = "tests_hidden"   # the private scenario folder

event = json.load(sys.stdin)
tool_input = event.get("tool_input", {})
# Flatten everything the tool call carries: path, pattern, command
text = json.dumps(tool_input).lower()

# Blocks Read, Grep, Glob, cat, grep -r, git diff, git show ...
if HIDDEN in text:
    print("Blocked: that folder is not available to the builder.",
          file=sys.stderr)
    sys.exit(2)   # exit 2 = refuse the call

sys.exit(0)       # everything else is fine
```

- **Register it:** add it as a PreToolUse hook for all tools in the builder's settings.
- **Broad git commands:** also block plain `git diff` and `git log -p` for the builder, since they can print the folder without naming it.
- **Leak log:** a second hook on the builder's replies can write a line to a log when a reply contains a phrase from a hidden scenario.

## Decisions and trade-offs

| Decision | Why | Trade-off |
|---|---|---|
| Block by folder name | Simple and easy to check | Needs a rule for broad git commands |
| Verifier returns only pass or fail and user view | Builder can fix without seeing the exam | Less detail, so fixes can take more rounds |
| Write scenarios from the product document | They are independent of the tickets | Someone must keep that document current |

## When to use it (and when not to)

Use it when:
- One agent both writes code and runs tests
- The feature has edge cases tickets will not mention, like refunds after chargebacks
- Money or compliance is involved

Skip it when:
- It is a throwaway script
- Nobody can write real scenarios yet

## Checklist

- [ ] Hidden scenarios written from the product document, not the tickets
- [ ] All of them sit in one folder
- [ ] Hook blocks read, search and git calls that touch it
- [ ] Only the verifier agent can run that folder
- [ ] Verifier replies with pass or fail and what a user would see
- [ ] Every bug that slips past review becomes a new hidden scenario

## My takeaway

A test the builder can read is a hint, not an exam. Keep a few scenarios private and let only a separate checker run them.
