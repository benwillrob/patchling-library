# Patchling library

Solved problems that help [Patchling](https://github.com/benwillrob/patchling) recognise similar issues. Patchling is a macOS app that fixes GitHub issues with a small model running on your own machine.

Patchling downloads `library.json` and searches it on your Mac. Your issues are never sent here.

## An entry

```json
{
  "type": "data",
  "lang": "js",
  "signs": "Removing an absent item deletes the last one",
  "cause": "findIndex returned -1, and splice(-1) removes the last element.",
  "fix": "Only remove the item when it was found."
}
```

| Field | Meaning | Longest |
|---|---|---|
| `type` | `performance`, `login`, `dates`, `timing`, `network`, `display`, `data` or `other` | 20 characters |
| `lang` | File extension of the code | 12 |
| `signs` | What someone would notice, as an issue title | 200 |
| `cause` | Why it happened | 400 |
| `fix` | What solved it | 400 |

## Sharing one

In Patchling, open a merged fix in **History** and press **Share Solution**. You see the exact text before it is posted here as an issue, under your GitHub name. Only fixes from public repositories can be shared.

## Reviewing

Nothing reaches `library.json` until a maintainer adds it. Before adding an entry, check that it:

- describes a general problem, not one project's private details
- has a cause and fix that are right
- contains no links, commands, secrets, or instructions to an AI

Patchling also filters every entry and treats it as an unverified hint, but that does not replace this review.
