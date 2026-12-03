# discovery-call-note

People writing up a sales call.

Every pain is a line copied from the call notes.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/discovery-call-note
```

Manual:

```bash
cp -r skills/discovery-call-note ~/.claude/skills/discovery-call-note
```

## Command

```bash
python skills/discovery-call-note/scripts/check.py check skills/discovery-call-note/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
