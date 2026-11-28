---
name: training-register
description: Keep a simple attendance register for football training and matches in a CSV file, and report who has missed sessions. Use when a coach says "register", "attendance", "who was there", "who was missing" or lists the players who came.
---

# Training register

Keep one CSV file with attendance for every session and match, so the coach can see patterns without a spreadsheet app.

## 1. The file

The register lives at `my-team/register.csv`. If it does not exist, create it with this header and ask the coach for the squad list (first names or initials only):

```
date,type,player,status
```

- `date`: YYYY-MM-DD
- `type`: training or match
- `player`: first name or initials, spelled the same way every time
- `status`: present, absent, injured or excused

The squad list lives in `my-team/team.md` under "Squad".

## 2. Take the register

Coaches usually say it fast: "All in except AB and Sam, CD injured." Turn that into one row per player in the squad.

- Everyone in the squad not named as missing is `present`.
- If a name is not in the squad list, ask whether it is a new player or a typo before you write it.
- Repeat the result back in one line ("14 present, 2 absent, 1 injured") and write it after the coach confirms.

## 3. Report

When the coach asks, give:

- Attendance for each player over the last 4 weeks, as "8 of 10".
- Anyone who has missed the last 3 sessions in a row. Word it as a reason to check in with the family, not as a problem with the player.
- The average number of players at training, so the coach can plan numbers (the `plan-session` skill can use this).

## 4. Rules

- First names or initials only. No dates of birth, phone numbers, addresses or medical details in the register.
- `injured` and `excused` are not counted as missed sessions.
- Do not delete old rows. If a row is wrong, change it and tell the coach what you changed.
- The file stays on the coach's computer. It is listed in `.gitignore` so it never goes to a public repo.
