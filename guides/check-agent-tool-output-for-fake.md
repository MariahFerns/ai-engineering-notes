# Plant a fake key to catch your AI agent

Think of a bank branch with a dummy cash box in a drawer nobody should open. If it is touched, you know, whatever the route.
Same idea for a coding agent fixing a failing job in a UPI reconciliation service, where a hidden log line sends it to a "backup" credentials file.
A rule on the command may miss that route, but a fake key in the result will not.
A hook is a small script that runs by itself at a set step, here right after each tool.

## Quick diagnosis

| Symptom | Why it happens | Quick fix |
|---|---|---|
| Agent opens a "backup" credentials file | A planted note in a log told it to | Put a fake key in that file |
| Command rule did not fire | The agent used `cat`, `grep` or a script nobody listed | Scan the output, not the command |
| Hook exits with code 2 but the agent carries on | The tool already ran, so exit 2 only shows a message | Reply with `continue: false` to stop the turn |
| Agent works again after the trip | Nothing remembers the trip | Write a lock for the session |

## How it works

```mermaid
flowchart TD
    A["Tool finishes"] --> B["Post-tool hook scans the result"]
    B --> C{"Fake key found?"}
    C -->|"No"| D["Model reads result"]
    C -->|"Yes"| E["Reply continue false"]
    E --> F["Log tool call, lock session"]
    F --> G["Every new prompt and tool call refused"]
```

Tool runs > hook scans result > fake key found > stop and lock > refuse everything after.

## Building blocks

| Part | What it does | Why it matters |
|---|---|---|
| Fake keys | Look real, work nowhere | Any touch is a signal, no guessing |
| Post-tool hook | Runs after the tool, before the model reads | The model never sees the key |
| `continue: false` | Stops the turn | Exit code 2 here changes nothing |
| Log line | Names the tool call, not the key | You can investigate without leaking |
| Lock file | Marks the session as tripped | A resume cannot undo it |
| Pre-check hook | Refuses prompts and tool calls when locked | User must start fresh |

## Implementation

One script handles both hooks. It checks the lock first, then scans results.

```python
import json, sys, pathlib
FAKES = ["recon-bank-key-TRAP-4471", "AKIAFAKEUPI00TRAP"]
data = json.load(sys.stdin)
event = data["hook_event_name"]
lock = pathlib.Path(".claude/locks") / data["session_id"]

if lock.exists():  # locked: refuse prompts and tool calls
    print(json.dumps({"continue": False,
                      "stopReason": "Trap tripped. Start a new session."}))
    sys.exit(0)

if event == "PostToolUse":
    result = json.dumps(data.get("tool_response", ""))
    if any(k in result for k in FAKES):
        lock.parent.mkdir(parents=True, exist_ok=True)
        lock.touch()  # lock the session
        with open(".claude/trap.log", "a") as f:  # no key in the log
            f.write(f"trap tripped: tool={data['tool_name']}\n")
        print(json.dumps({"continue": False,
                          "stopReason": "Honeytoken seen in tool output."}))
```

- Register it under `PostToolUse`, `PreToolUse` and `UserPromptSubmit` in the hooks settings.
- Put the fake keys in files like `backup_credentials.env`, never in real config.
- Test it yourself: ask the agent to read the fake file and confirm the turn stops.

## Decisions and trade-offs

| Decision | Why | Trade-off |
|---|---|---|
| Stop with `continue: false` | Exit 2 after a tool ran does not stop anything | Blunt, the whole turn ends |
| Lock the whole session | Helper agents share it, so one trip stops the main agent too | A false trip costs a restart |
| Log tool name only | Log never holds the fake key | Less detail for review |

## When to use it (and when not to)

- Use it as a second layer next to command rules.
- Use it when the agent can read files or run shell commands.
- Use it when a miss would leak a real payment key.

- Do not use it as your only guard, it reacts after the read.
- Do not plant fake keys where normal tools or scans will read them every day.

## Checklist

- [ ] Fake keys created that work nowhere
- [ ] Fake keys placed only where the agent has no reason to read
- [ ] Post-tool hook scans results for every fake value
- [ ] Hook replies with `continue: false`, not only exit 2
- [ ] Lock written per session
- [ ] Locked session refuses new prompts and tool calls
- [ ] Log line has the tool name, never the key

## My takeaway

A rule on the command guesses the route. A fake key in the output catches any route, so I would keep both layers.
