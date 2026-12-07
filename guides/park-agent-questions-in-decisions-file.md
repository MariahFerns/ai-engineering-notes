# Stop answering every agent question instantly

Take a fictional bank's card dispute support agent. A customer says a payment is not theirs, and the agent asks, "Can I tell the customer a refund is coming?" A busy reviewer types "yes" before checking the transaction. The reply goes out, and the charge turns out to be genuine. Instant answers in payments get ahead of the checking.

It gets worse with three agents running, each pinging you every few minutes. Say the same team is also moving a card tokenisation service to a new database: one agent asks which date format the settlement file should use, another asks if an old column can be dropped. The fix is the same: park the questions in one file and answer them together, after a proper look.

## Quick diagnosis

| Symptom | Why it happens | Quick fix |
|---|---|---|
| You reply to agents all day | Questions are treated like chat messages | Agent writes the question in a file instead |
| Agents sit idle waiting | Every doubt blocks the work | Agent picks a safe default and continues |
| You answer without checking the transaction | You are switching tasks too often | Answer all questions in one sitting, with the records open |
| Wrong guesses spread | No record of what was assumed | Log the option chosen next to each question |

## How it works

```mermaid
flowchart TD
A["Agent hits a doubt"] --> B["Appends question, two options and its pick to decisions.md"]
B --> C{"Can the choice be undone?"}
C -->|"Yes"| D["Continues with the safe option"]
C -->|"No"| E["Stops and waits for you"]
D --> F["You review decisions.md at set times"]
F --> G["Agent redoes only the overruled steps"]
```

Doubt > write it down > safe default or stop > review slot > redo only what changed.

## Building blocks

| Part | What it does | Why it matters |
|---|---|---|
| Rule in agent instructions | Tells the agent to log instead of ask | Changes the habit at the source |
| decisions.md | One shared file for all agents | One place to clear, not three chats |
| Two options plus a pick | Makes your answer a quick yes or no | Review takes seconds |
| Reversible test | Separates safe guesses from risky ones | Stops the agent making a permanent mistake |
| Review slots | Fixed times, for example morning and evening | Protects your focus in between |

## Implementation

This is a rule you can paste into the agent's instructions file, plus the file it writes to.

```markdown
## When you are unsure
Do not ask me. Append an entry to decisions.md and keep working.

Entry format:
- Agent: <your name>
- Question: <one line>
- Option A: <...>
- Option B: <...>
- Chosen: <A or B>, because <short reason>
- Reversible: yes or no

Rules:
- If Reversible is yes, continue with your chosen option.
- If Reversible is no (telling a customer a refund is
  approved, dropping a column, deleting data, changing a
  live config), stop that task and say so
  in decisions.md. Work on something else.
```

A filled entry for the card dispute agent:

```markdown
- Agent: dispute-support
- Question: Tell the customer the refund is approved?
- Option A: Say the dispute is under review
- Option B: Say the refund is approved
- Chosen: A, because the transaction is not checked yet
- Reversible: no, a promise to the customer cannot be taken back
```

And one for the tokenisation move:

```markdown
- Agent: settlement-file
- Question: Which date format for the settlement file?
- Option A: DD-MM-YYYY
- Option B: YYYY-MM-DD
- Chosen: B, because it sorts correctly and is easy to change later
- Reversible: yes
```

- **Plug it in:** add the rule to every agent that runs in parallel, all pointing at the same file.
- **Review:** open the file twice a day, with the transaction records beside it, and write your answer under each entry.
- **Redo:** tell the agent to redo only the entries where you picked the other option.

## Decisions and trade-offs

| Decision | Why | Trade-off |
|---|---|---|
| Safe default over waiting | Agent keeps moving | Some work may need redoing |
| Stop on irreversible choices | Avoids permanent damage | Agent may idle on that task |
| Two review slots a day | Predictable focus time | Slow answers on urgent doubts |

## When to use it (and when not to)

Use it when:
- You run several agents at once
- Most doubts are small, like formats and names
- Work can be redone cheaply

Skip it when:
- A wrong guess costs real money or data
- You run a single short task and can just answer
- The doubt is about what the task even is

## Checklist

- [ ] Rule added to each agent's instructions
- [ ] One decisions.md that all agents write to
- [ ] Every entry has two options and a chosen one
- [ ] Irreversible actions listed so the agent stops
- [ ] Two fixed review times written in your calendar
- [ ] Agent told to redo only the overruled steps

## My takeaway

An agent question is not a chat message, so it does not need an instant reply. In payments, a quick yes can go out before the transaction is checked. Let the agent write the question down, choose safely and wait for your next review slot.
