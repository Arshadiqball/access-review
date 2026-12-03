# access-review

People reviewing who can call a service.

Every principal is on the access list.

The script is the gate. Claude drafts. The script accepts or rejects. Nothing is sent.

## Install

```bash
npx skills add Arshadiqball/access-review
```

Manual:

```bash
cp -r skills/access-review ~/.claude/skills/access-review
```

## Command

```bash
python skills/access-review/scripts/check.py check skills/access-review/examples/input.json
```

## Test

```bash
python -m unittest discover -s tests -v
```

Python 3.11 or newer. The standard library is enough.

## What it does not do

It does not send, post, submit, or log into an account. The last step is a question: ship it, or change it?
