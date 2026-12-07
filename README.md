# Site Weather skill

An open-source [Agent Skills](https://agentskills.io) file for the **Site Weather** Forge app (Codegeist 2026). It teaches any MCP-capable agent how to use the app's four tools safely: what Stop / Caution / Clear mean, how far to trust a forecast, and how to move a job only with the user's agreement.

## Use it

1. Install the Site Weather app on your Jira site and set a job site for a project (Space settings → Site weather; called Project settings in older Jira).
2. A site admin turns on the app's MCP tools: Atlassian Administration → Apps → Sites → your site → Connected apps → Site Weather → Tools → **Enable tools**.
3. Add the remote MCP server `https://mcp.atlassian.com/forge/190f21c6-a34b-4186-8ec0-68c34ac6092e` to your agent and sign in.
4. Copy the `site-weather/` folder into your agent's skills folder (any agent that reads `SKILL.md` skills).

Then ask, for example: *"Which jobs in project RIV are at risk from weather this week?"*

## What is inside

- `site-weather/SKILL.md`: when to use each tool, how to read the results, and the steps for moving a job (check first, propose the first clear day, show the knock-on moves, move only after agreement, pass the agreed items in `onlyItems`).

Forecast data in tool results comes from [Open-Meteo](https://open-meteo.com) (CC BY 4.0).

## License

MIT, see `LICENSE`.
