# explain-row-lock

People quoting a row estimate from EXPLAIN.

The row estimate is the number in the EXPLAIN output.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/explain-row-lock
```

Manual:

```bash
cp -r skills/explain-row-lock ~/.claude/skills/explain-row-lock
```

## Command

```bash
python skills/explain-row-lock/scripts/check.py check skills/explain-row-lock/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
