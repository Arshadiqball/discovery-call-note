---
name: discovery-call-note
description: "Copies pains from the call notes and rejects a pain that was not said. Use when writing discovery notes, a call recap, or a first-meeting summary."
license: MIT
---

# Discovery call note

Every pain is a line copied from the call notes.

This is for People writing up a sales call. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the call notes. Copy the pains. Do not add a pain they did not say.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "notes": "The buyer loses leads after 6 pm. The form has no owner.",
  "lines": [
    "The buyer loses leads after 6 pm",
    "The form has no owner"
  ]
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the pains.

Ask: Ship it, or change it?
