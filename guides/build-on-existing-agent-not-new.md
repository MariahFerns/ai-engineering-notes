# Use an existing agent as a harness, don't build one

Companies now use an existing agent as a harness and build on top of it, instead of writing the same agent code for every project. A harness is the ready-made part of an agent: the loop, tool calling, file access and permission checks. The loop is the code that asks the model what to do, runs the tool it picks, and repeats until the task is done. Here is a fictional bank's card dispute helper, built two ways, to show what you stop writing when you start from a harness.

## Own loop vs existing agent as harness

| | Write your own loop | Use an existing agent as harness |
|---|---|---|
| Agent loop | You write it | Already there |
| File and shell tools | You build and test them | Built in, you pick which to allow |
| Permissions | You design them | A setting, for example read only |
| Your domain tools | You write them | You write them (same effort) |
| Instructions | You write them | You write them (same effort) |
| Control | Full | Less, you extend only |
| Time to first working version | Days | Hours |

Read it in words: the top rows are the harness you can borrow, the bottom rows are your real work.

## What stays yours

| Part | What it does | Why it matters |
|---|---|---|
| System prompt | Says who the agent is and what it must never do | This is your domain knowledge |
| Allowed tools | Lists the few tools it may use | Smaller list, smaller risk |
| Domain tool | Reads dispute data for one case | The agent cannot guess your data |
| Permission mode | Decides what needs a human yes | Keeps writes under control |
| Rules or hooks | Checks before or after a tool call | Where compliance rules live |

## Small build

The helper reads one dispute folder and writes a summary. It cannot edit files or run commands.

```python
# pip install claude-agent-sdk  (check the current docs for exact option names)
import asyncio
from claude_agent_sdk import query, ClaudeAgentOptions

PROMPT = """You help a card dispute officer.
Read only the files in the current folder.
Write a 5 line summary: merchant, amount, date, customer claim, missing proof.
Never print a full card number. If you see one, mask all but the last 4 digits.
If proof is missing, say so. Do not guess."""

options = ClaudeAgentOptions(
    system_prompt=PROMPT,
    allowed_tools=["Read", "Grep", "Glob"],  # read only
    disallowed_tools=["Bash", "Write", "Edit"],  # blocked even if asked
    cwd="./disputes/case_1042",              # the folder it can see
)

async def main():
    async for message in query(prompt="Summarise this dispute.", options=options):
        print(message)

asyncio.run(main())
```

- **Loop code written:** zero. The agent already reads files, searches and decides when to stop.
- **Your layer:** the prompt, the tool list and the folder.
- **Next step:** add a check that blocks any output containing 16 digits.

## Decisions and trade-offs

| Decision | Why | Trade-off |
|---|---|---|
| Start from a ready-made agent | Skip the plumbing, test faster | You follow its behaviour and updates |
| Keep the tool list tiny | Fewer ways to go wrong | Some tasks need a new tool |
| Own loop for fixed workflows | Exact steps, approvals, checkpoints | More code to maintain |

## When to use it (and when not to)

Use it when:
- The task is open ended, like reading files and writing a summary
- You want a working version this week
- Several projects need the same basics

Skip it when:
- The steps are fixed and each needs a human approval
- You must use many different model vendors
- You need to control every step of the loop

## Checklist

- [ ] List what my agent needs: loop, tools, permissions, rules
- [ ] Mark which of these a ready-made agent already gives
- [ ] Write the system prompt with clear never rules
- [ ] Allow only the tools the task needs
- [ ] Point it at one folder, not the whole disk
- [ ] Add a check on the output for sensitive data

## My takeaway

I think the loop is becoming the part we borrow, and the instructions, tools and rules are the part we own. Writing your own loop still makes sense when the steps are fixed.
