# sqlite-pragma-allow

People setting pragmas the app already chose.

Every pragma is on the app list.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/sqlite-pragma-allow
```

Manual:

```bash
cp -r skills/sqlite-pragma-allow ~/.claude/skills/sqlite-pragma-allow
```

## Command

```bash
python skills/sqlite-pragma-allow/scripts/check.py check skills/sqlite-pragma-allow/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
