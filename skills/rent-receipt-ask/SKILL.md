---
name: rent-receipt-ask
description: "Checks a receipt request against the payment note. Use when asking a landlord for a rent receipt."
license: MIT
---

# Rent receipt ask

The amount and the month are the ones in the payment note.

This is for Tenants who paid and need the receipt. The script is the gate. Fix the draft until `pass` is true. Do not send, post, file, or submit it.

## Ask for

Paste the records first. The draft may use only names, dates, and amounts copied from those records.

Do not invent numbers, names, dates, or quotes. If an input is missing, ask for it.

## Draft

Use this shape. The file `examples/input.json` is a passing example.

```json
{
  "records": "March rent 1800 paid on 2026-03-02.",
  "anchor": "rent receipt",
  "fact": "March rent",
  "draft": "Please send a rent receipt for March rent of 1800 paid on 2026-03-02."
}
```

## Check

From this skill directory:

```bash
python scripts/check.py check input.json
```

Read `pass` and `violations`. If `pass` is false, change the draft and run the script again. Do not delete a violation to make it pass.

## Show this, then stop

Show the draft and the record each number came from. Do not send it.

Ask: Ship it, or change it?
