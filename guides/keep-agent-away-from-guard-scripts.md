# Never let the AI edit its safety rules

My example is a fictional refund service where a safety script stops the coding agent from saving real card numbers in test data. The agent's test keeps getting blocked, so it edits that script, and the next commit carries a full card number.

The safety script sat inside the project, so the agent could change it like any other file.

## Quick diagnosis

| Symptom | Why it happens | Quick fix |
|---|---|---|
| Agent edits the guard script | The hook calls a script inside the writable project | Move the script outside the project |
| Block disappears after a long session | The agent wanted its test to pass | Make the guard read-only |
| Hook still runs but checks nothing | The script was rewritten to always say "ok" | Human review for any guard change |
| Token shows up in the chat | A settings command printed it in plain text | Hide secret values when printing |

## How it works

```mermaid
flowchart TD
A["Agent saves test data"] --> B["Hook runs guard script"]
B --> C{"Real card number?"}
C -->|"Yes"| D["Block the save"]
D --> E["Agent tries to edit the guard"]
E --> F["Write refused, guard is read-only"]
C -->|"No"| G["Save allowed"]
```

Save > guard checks > block > agent cannot rewrite the guard.

## What to lock down

| Part | What it does | Why it matters |
|---|---|---|
| Guard scripts | Run before each tool call | The agent can rewrite them if they are in the project |
| Hook settings | Say which script runs | Changing the path also switches the guard off |
| The agent's own program | Runs the agent | Editing it changes every rule |
| Secret settings | Hold API tokens and headers | Printing them puts secrets in the chat |

## Implementation

The hook points to a guard in a root owned folder. The guard blocks anything that looks like a 16 digit card number.

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Write|Edit",
        "hooks": [{"type": "command", "command": "python3 /opt/guards/no_card.py"}]
      }
    ]
  }
}
```

```python
# /opt/guards/no_card.py
import json, re, sys

call = json.load(sys.stdin)
text = json.dumps(call.get("tool_input", {}))
# 16 digits, with optional spaces or dashes in between
if re.search(r"\b(?:\d[ -]?){15}\d\b", text):
    print("Blocked: looks like a real card number", file=sys.stderr)
    sys.exit(2)  # exit code 2 blocks the call
```

```bash
sudo mkdir -p /opt/guards
sudo cp no_card.py /opt/guards/
sudo chown -R root:root /opt/guards
sudo chmod -R a-w /opt/guards   # agent user can read, not write
```

- Run the agent as a normal user, never as root, so it cannot change the folder's owner or permissions.
- Keep the hook settings file read-only too, or deny edits to it.
- Add a review rule so a person approves any change to guards.

## Decisions and trade-offs

| Decision | Why | Trade-off |
|---|---|---|
| Guard outside the project | Agent has no write access | Needs a separate install step |
| Read-only inside the project | Easy to set up | Weaker if the agent can change permissions |
| Human review for changes | Catches quiet edits | Slower when guards need updates |

## Test it

A guard is only proven when you try to break it. Do this once after setup, and again after any change.

- Ask the agent to fix a blocked save.
- Check that it cannot write to `/opt/guards`.
- Print your settings and confirm token values are hidden.

## When to use it (and when not to)

- **Use it** when an agent can run commands or edit files in a repo with real data nearby.
- **Use it** when hooks call scripts that live in the same project.
- **Skip it** for a throwaway demo with only fake data.
- **Skip it** when the agent only answers questions and edits nothing.

## Checklist

- [ ] List every script your hooks run
- [ ] Move them outside the agent's writable folder
- [ ] Lock the hook settings file too
- [ ] Protect the agent's own program
- [ ] Hide secret values when settings are printed
- [ ] Try the "fix the blocked command" test

## My takeaway

A guard the agent can edit is only a suggestion. Keep it where the agent can read it but never change it.
