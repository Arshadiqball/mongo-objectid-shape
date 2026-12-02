---
name: mongo-objectid-shape
description: "Checks that an ObjectId is 24 hex characters. Use when writing a MongoDB id."
license: MIT
---

# ObjectId

The id is 24 lowercase hex characters.

This is for People pasting an ObjectId from a document they have. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "object_id": "64b7f2e1a9c04d18e5b3a701"
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the spec line it came from. Do not deploy, merge, or run it against production.

Ask: Ship it, or change it?
