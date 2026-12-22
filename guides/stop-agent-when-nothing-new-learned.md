# Stop the bot when it learns nothing new

A customer disputes a Rs 12,000 hotel booking, and our fictional bank's assistant shows "we are looking into it" for a whole day. I wanted a simple way to catch an assistant that is busy but going nowhere.

## Quick diagnosis

| Symptom | Why it happens | Quick fix |
|---|---|---|
| Status stuck for hours, bill keeps growing | Memory trimming drops the page it needs next | Check each step for new information |
| Same file fetched again and again | Rereading one page pushes the other out | Stop after a few steps with nothing new |
| Step limit never triggers | Every step looks like real work | Count progress, not steps |
| Nobody notices until the invoice | Cost is tracked only in total | Track cost per case |

## How it works

The assistant needs the card statement and the hotel's reply side by side. Its memory is small, so it trims old material to make room.

Each reread pushes the other page out, so it never holds both.

```mermaid
flowchart TD
A["Assistant takes a step"] --> B["Compare result with what it has seen"]
B --> C{"New text or new kind of action?"}
C -->|"Yes"| D["Reset the counter, carry on"]
C -->|"No"| E["Add one to the stale counter"]
E --> F{"Counter reached the limit?"}
F -->|"No"| A
F -->|"Yes"| G["Stop and hand to a person with a note"]
```

Step > compare > new or not > carry on, or count up > stop at the limit.

## Building blocks

| Part | What it does | Why it matters |
|---|---|---|
| Seen set | Remembers every line the assistant has read | It lives outside the assistant's trimmed memory |
| Progress test | New line or new kind of action counts | A reread gives nothing new |
| Stale counter | Counts steps in a row with no progress | One quiet step is fine, three is not |
| Handoff note | Lists the case and what was already done | The person starts where the bot stopped |
| Cost per case | Tokens used for each dispute | A silent loop shows as a spike |

## Implementation

This small guard sits outside the assistant. It keeps its own record, so trimming cannot make it forget.

```python
class ProgressGuard:
    def __init__(self, patience=3):
        self.seen_lines = set()    # every line read so far
        self.seen_actions = set()  # kinds of action tried
        self.stale = 0
        self.patience = patience

    def step(self, action, result_text):
        lines = set(result_text.splitlines())
        new_text = bool(lines - self.seen_lines)
        new_action = action not in self.seen_actions
        self.seen_lines |= lines
        self.seen_actions.add(action)

        # progress only if something was truly new
        self.stale = 0 if (new_text or new_action) else self.stale + 1
        return self.stale >= self.patience  # True means stop

guard = ProgressGuard()
# inside your loop, after each tool call:
# if guard.step(("read", "card_statement"), text):
#     hand_to_person(case_id, sorted(guard.seen_actions))
#     break
```

- **Where to plug in:** right after each tool call, before the next model call.
- **Keep the record outside:** never ask the assistant what it has seen.
- **Handoff:** pass the case id and the list of actions, so the person sees what was done.

## Decisions and trade-offs

| Decision | Why | Trade-off |
|---|---|---|
| Patience of 3 steps | One or two quiet steps are normal | A real loop burns 3 steps first |
| Compare by line | Cheap and easy to read | A reworded page can look new |
| Stop and hand over | A person can fix what trimming broke | Some cases need a person for a rare reason |

## When to use it (and when not to)

Use it when:
- The assistant runs many steps without a person watching
- Its memory is trimmed to save space
- Each step costs real money

Skip it when:
- The task is one or two steps long
- You already compare every result against a fixed checklist

## Checklist

- [ ] Keep a record of what was read outside the assistant's memory
- [ ] Count a step as progress only for new text or a new kind of action
- [ ] Pick a patience limit, three is a good start
- [ ] Stop and hand over with a short note
- [ ] Track token cost per case and alert on spikes

## My takeaway

A step limit counts steps, but the real question is whether a step taught the bot anything. Checking for something new catches the loop that a limit misses.
