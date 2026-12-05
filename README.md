# Football Coach OS

A free starter kit that turns Claude into a coaching assistant for your grassroots football team.

You download this folder, open it with Claude Code, answer a few questions about your team, and Claude can then plan sessions, help you reflect after matches, write player feedback, draft messages to parents and keep your training register.

**[Join AI Football Skool (free)](https://www.skool.com/aifootball)** for the step-by-step lesson, help when you get stuck, and other coaches sharing what they built.

## Who it is for

Volunteer and grassroots coaches who:

- coach one team, any age from under 7 to adult
- have a computer (Mac, Windows or Linux)
- are happy to type a few commands the first time, following the lesson

You do not need to know how to code.

## What you get

| Skill | Say something like | What you get |
|---|---|---|
| `plan-session` | "Plan a 60 minute session for 12 U10s on passing" | A session with an arrival game, a practice, a game and a kit list, plus changes for more or fewer players |
| `match-reflection` | "Reflect on today's match" | Five short questions, a saved reflection and one focus for the next session |
| `player-feedback` | "Feedback note for JS for their parents" | A short, fair note: what they do well, one thing to work on, how to practise it |
| `parent-message` | "Message the parents, training is cancelled" | A clear draft for the group chat that you read, change and send yourself |
| `training-register` | "Register: all in except AB and Sam" | Attendance saved to a CSV file, and a report of who has missed sessions |
| `equal-game-time` | "Sub plan: 10 players, 7v7, 40 minutes" | A rotation table where every player gets a fair share of minutes |
| `match-day-plan` | "Match prep for our next game" | A one-page plan: shape, roles, team talk, half time questions |
| `small-sided-game` | "A game to practise finishing" | A small-sided game with one rule linked to the skill |
| `team-audit` | "Audit my team" | A check of your team file and which skills you use, with one fix to do first |
| `level-up` | "Level up" | The next skill to try, picked from what is in your team file |

Claude also follows the rules in [`CLAUDE.md`](CLAUDE.md): it knows your team from `my-team/team.md`, uses British English, and keeps children's details to first names or initials.

## Your first win in 10 minutes

Follow Quick start below, then type `Plan a 60 minute session for 12 U10s on passing`. You get a session you can run at your next training.

This is the shape of the answer (made-up team, see [`examples/`](examples/) for more):

```
Session: Passing and receiving, U10, 12 players, 60 minutes
Focus: Pass, then move to a new space.

1. Arrival game (10): 4 small grids, 3 players per grid, 1 ball. Pass to a team mate, then
   find a new space. Coaching points: look before you pass, use the inside of the foot.
2. Practice (20): 20 x 20 metres, 3 teams of 4. Two teams keep the ball, one defends.
   ...
Kit list: 12 balls, 30 cones, 2 sets of bibs
If 2 fewer players: use 2 teams of 5 and no defenders in the middle
```

## Quick start

1. Install Claude Code. Instructions: <https://docs.claude.com/en/docs/claude-code/overview>
2. Download this folder. Either select **Code** then **Download ZIP** on this page and unzip it, or run:

   ```
   git clone https://github.com/360tft/football-coach-os.git
   ```

3. Open a terminal in the folder and start Claude:

   ```
   cd football-coach-os
   claude
   ```

4. Type: `Set up my team`. Claude asks you about your team, one question at a time, and writes `my-team/team.md`.
5. Try a skill: `Plan a session for next training`.
6. After a few weeks, type `Audit my team`, then `Level up`. Claude reads your files and tells you what to add next.

## Connect FootballGPT (optional)

FootballGPT can plug into Claude so it can search a practice library, build session plans and create animated practices that save to your FootballGPT account. It needs a FootballGPT account. Steps are in [`connections.md`](connections.md).

## What is in the folder

```
football-coach-os/
  CLAUDE.md            How Claude behaves as your coaching assistant
  connections.md       How to connect FootballGPT
  .claude/skills/      The ten skills, one folder each
  examples/            Sample answers for a made-up team
  my-team/
    team.example.md    An example team file (made-up details)
    team.md            Your team file (created at setup, never pushed)
    register.csv       Your training register (never pushed)
    sessions/          Saved session plans
    reflections/       Saved match reflections
    players/           One feedback note file per player
```

Everything in `my-team/` except the example stays on your computer. The `.gitignore` file stops it going to GitHub if you put your copy online.

## What is new in v2

Two skills read your own files and tell you what to do next: `team-audit` and `level-up`. See [`CHANGELOG.md`](CHANGELOG.md).

## Your players' details

You coach children, so this kit is set up to hold as little about them as possible:

- First names or initials only.
- No dates of birth, addresses, phone numbers or medical details.
- Claude drafts parent messages. You send them.

Follow your club's and your football association's safeguarding policy at all times. This kit does not replace it.

## Only want the skills?

The eight coaching skills are also in [360tft/football-ai-skills](https://github.com/360tft/football-ai-skills), ready to add to Claude on the web or to any other project.

## Who made it

Kevin Middleton, 360TFT. UEFA Licensed, coached since 2010, coached over 1,000 players, worked at every level of the game.

**[Join AI Football Skool (free)](https://www.skool.com/aifootball)**

## Licence

MIT. See [`LICENSE`](LICENSE). Use it, change it and share it with your club.
