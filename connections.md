# Connect FootballGPT

FootballGPT is a football coaching assistant. Its connector (an MCP server) lets Claude use it for you. Once it is connected, Claude can:

- read your FootballGPT coaching setup, so answers fit your team
- answer coaching questions
- generate a full session plan
- search the practice library by topic, category and age group
- create an animated practice that saves to your FootballGPT account and returns a link
- adapt a practice for fewer players, a younger age group or a smaller space
- turn notes on the opposition into a short match plan
- plan fair substitutions and minutes for each player
- build a development plan for one player
- list your saved sessions, match preparations and reflections

Connector overview: <https://footballgpt.co/mcp>
The full list and what each tool can read: <https://footballgpt.co/help/mcp>

You need a FootballGPT account. What you can use depends on your account.

Connector address:

```
https://footballgpt.co/api/mcp/stream
```

## Claude Code (this kit)

1. In a terminal, inside the `football-coach-os` folder, run:

   ```
   claude mcp add --transport http footballgpt https://footballgpt.co/api/mcp/stream
   ```

2. Start Claude with `claude`, then type `/mcp`.
3. Select `footballgpt` and choose to sign in. A browser window opens.
4. Sign in to FootballGPT and approve the connection.
5. Back in Claude, ask: `Use FootballGPT to search for a 1v1 practice for U9s`.

## Claude on the web or the desktop app

1. Open Claude and go to **Customize**, then **Connectors**.
2. Select the plus sign, then **Add custom connector**.
3. Paste the connector address above.
4. Choose **Connect**, sign in to FootballGPT and approve the connection.
5. Start a new chat and switch FootballGPT on from the connectors menu.

If you use Claude through work or school, your organisation owner may need to add the connector first.

## What it shares

When you connect from Claude, FootballGPT can share your coaching setup and the details you have saved in FootballGPT, which can include players' names. Read <https://footballgpt.co/help/mcp> before you connect, and only save in FootballGPT what you are happy to share with Claude.

## Disconnect

- Claude Code: `claude mcp remove footballgpt`
- Claude on the web: **Customize**, **Connectors**, then remove FootballGPT.

Stuck? Ask in [AI Football Skool (free)](https://www.skool.com/aifootball).
