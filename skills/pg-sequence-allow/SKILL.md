---
name: pg-sequence-allow
description: "Checks that every sequence is on the database list. Use when writing nextval or OWNED BY."
license: MIT
---

# Sequences

Every sequence is on the database list.

This is for People using a sequence the database already has. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the spec, schema, or allow list first. The draft may use only names and numbers copied from it.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "schema": [
    "invoices_id_seq",
    "orders_id_seq"
  ],
  "used": [
    "invoices_id_seq"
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

Show the draft and the spec line it came from. Do not deploy, merge, or run it against production.

Ask: Ship it, or change it?
