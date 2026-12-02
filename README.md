# rent-receipt-ask

Tenants who paid and need the receipt.

The amount and the month are the ones in the payment note.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/rent-receipt-ask
```

Manual:

```bash
cp -r skills/rent-receipt-ask ~/.claude/skills/rent-receipt-ask
```

## Command

```bash
python skills/rent-receipt-ask/scripts/check.py check skills/rent-receipt-ask/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
