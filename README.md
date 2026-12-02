# mongo-objectid-shape

People pasting an ObjectId from a document they have.

The id is 24 lowercase hex characters.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/mongo-objectid-shape
```

Manual:

```bash
cp -r skills/mongo-objectid-shape ~/.claude/skills/mongo-objectid-shape
```

## Command

```bash
python skills/mongo-objectid-shape/scripts/check.py check skills/mongo-objectid-shape/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
