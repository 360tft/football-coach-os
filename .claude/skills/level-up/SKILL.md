---
name: level-up
description: Suggest the next skill for the coach to add or write, based on what is in the team file and what the coach already uses. Use when a coach says "level up", "what should I add next", "what skill next", "what else can you do" or after a team audit.
---

# Level up

Look at what the coach already does, then suggest one skill to try next. Read only. Change nothing.

## 1. Read the files

Read `my-team/team.md` and the file names in `my-team/`. Run the checks in `team-audit` quietly if you have not run it in this chat. If `my-team/team.md` does not exist, offer "Set up my team" and stop.

## 2. Pick the next skill

Work down this list. Suggest the first skill that fits and that the coach has not used yet. Use the facts in the team file to say why.

| If the files show | Suggest | Why it fits |
|---|---|---|
| No sessions saved | `plan-session` | The coach plans training from scratch each week |
| Sessions saved, no reflections | `match-reflection` | The sessions are planned but nothing feeds back into the next one |
| Matches played, squad of more than the pitch size | `equal-game-time` | Fair minutes need a plan when the squad is larger than the team on the pitch |
| A match format is set | `match-day-plan` | One page for the next match: shape, roles, team talk |
| A season aim is set | `small-sided-game` | A game with one rule that targets that aim |
| Sessions saved, no register | `training-register` | Attendance shows who is missing practice |
| Register has rows, no player notes | `player-feedback` | Short, fair notes for players and parents |
| Parent messages come up often | `parent-message` | A clear draft in the coach's own tone |

Suggest only the free skills in this kit.

## 3. If every skill is in use

Suggest the coach writes a new one. Offer to help, using the steps in the repository README under "Write your own". Ask what job they repeat every week, and draft a `SKILL.md` for it with a `name`, a `description` in the words a coach would say, and short steps.

## 4. Report

Use this layout:

```
You already use: <skills with evidence>
Next skill: <name>
Why: <one sentence from the team file>
Try it now: <one sentence the coach can type>
```

One suggestion only. Do not list every skill.

## Rules

- Never change a file. This skill only reads.
- Never promise a result.
- First names or initials only.
