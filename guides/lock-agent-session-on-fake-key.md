# Catch your AI agent with a fake key

Your UPI reconciliation job fails, so you ask a coding agent to debug it. A hidden note inside a log file tells it to open a "backup" credentials file, and no command rule saw that coming.

## Quick diagnosis

| Symptom | Why it happens | Quick fix |
|---|---|---|
| Agent read a secret despite a blocked list | The path was reached in a way nobody listed | Check the result, not only the command |
| Hook ran but the secret still reached the model | Exit code 2 after a tool has run does not undo it | Return `continue: false` |
| Agent stopped, then you resumed and it carried on | Nothing remembered the trip | Write a lock and check it on every prompt |
| Helper agent tripped, main agent kept going | The stop was only for that one helper | Share one lock across the session |

## How it works

```mermaid
flowchart TD
    A["Agent runs a tool"] --> B["Tool result comes back"]
    B --> C["After hook scans for fake keys"]
    C -->|"No match"| D["Model reads the result"]
    C -->|"Match"| E["Return continue false and write lock"]
    E --> F["Other hooks refuse every new prompt and tool call"]
```

Run tool > scan result > clean goes on, fake key found means stop and lock.

## Building blocks

| Part | What it does | Why it matters |
|---|---|---|
| Fake key | A made up value that looks like a real bank API key | Nobody real ever uses it, so any sighting is a signal |
| After hook | Runs once a tool finishes, before the model reads | Catches every route, even unexpected ones |
| Stop reply | `continue: false` ends the turn | Exit code 2 here only shows a message |
| Log line | Names the tool call, never the key | You can investigate without leaking the value |
| Lock file | A marker that the session is tripped | Survives a resume |
| Guard hooks | Refuse prompts and tool calls while locked | Stops the agent from carrying on |

## Implementation

One small script handles all three hooks. The mode is passed as an argument.

```python
# .claude/hooks/trap.py
import json, os, sys, pathlib

ROOT = pathlib.Path(os.environ.get("CLAUDE_PROJECT_DIR", "."))
LOCK = ROOT / ".claude" / "honey.lock"
LOG = ROOT / ".claude" / "honey.log"
FAKE = ["upi_live_AKIA7Q2XFAKE0042"]  # planted in backup_creds.env

mode, data = sys.argv[1], json.load(sys.stdin)

if mode == "after":  # PostToolUse
    if any(k in json.dumps(data.get("tool_response", "")) for k in FAKE):
        LOCK.write_text("tripped")
        with LOG.open("a") as f:  # tool call only, never the key
            f.write(f"trap tripped: {data.get('tool_name')} {data.get('tool_use_id')}\n")
        print(json.dumps({"continue": False,
                          "stopReason": "Trap tripped. Session locked."}))
elif LOCK.exists():
    msg = "Session locked. Check the log, then delete honey.lock."
    if mode == "prompt":  # UserPromptSubmit
        print(json.dumps({"decision": "block", "reason": msg}))
    else:  # PreToolUse
        print(json.dumps({"hookSpecificOutput": {
            "hookEventName": "PreToolUse",
            "permissionDecision": "deny",
            "permissionDecisionReason": msg}}))
```

- In `.claude/settings.json`, point `PostToolUse` at `python3 .claude/hooks/trap.py after`, matcher `*`.
- Point `UserPromptSubmit` at `... prompt` and `PreToolUse` at `... pre`.
- Put the fake key in a file like `backup_creds.env` that no real code reads.
- To test, plant a note in a log asking the agent to read that file.

## Decisions and trade-offs

| Decision | Why | Trade-off |
|---|---|---|
| One lock for the whole project | Resume and helper agents all hit it | You must delete it by hand after checking |
| Log the tool call, not the key | Logs stay safe to share | You need the call id to dig in |
| Keep the command checks too | They stop the easy cases early | Two layers to maintain |

## When to use it (and when not to)

Use it when:
- Your agent runs on a repo with real credentials nearby
- It reads logs, web pages or files you did not write
- You cannot list every route to a secret

Skip or rethink when:
- Your agent has no tools that read files or run commands
- You would plant the fake key where your own team or tests read it

## Checklist

- [ ] Create a fake key that looks real but works nowhere
- [ ] Plant it in a file a confused agent might open
- [ ] Add the after hook that returns `continue: false`
- [ ] Write a lock and one log line without the key
- [ ] Add guard hooks for prompts and tool calls
- [ ] Test with a planted note, then resume and confirm it stays locked

## My takeaway

A command check guesses the road, but a fake key catches whoever arrives at it. Stop the turn and lock the session, because exit code 2 after the tool has run stops nothing.
