---
name: site-weather
description: Plan outdoor work in Jira around the weather with the Site Weather MCP tools. Use when the user asks which jobs are at risk from weather, whether a work item is safe to do on its due date, who to warn about a weather problem, or to move a job (and the work it blocks) to the first clear day. Requires the Site Weather Forge app's MCP server to be connected.
---

# Site Weather

Site Weather is an Atlassian Forge app. It checks dated outdoor work items in a Jira project against the forecast for the project's job site, for the real shift hours, and says **Stop**, **Caution** or **Clear**. These tools let you use it from any agent through the Atlassian MCP server.

## Connect

- MCP server: `https://mcp.atlassian.com/forge/190f21c6-a34b-4186-8ec0-68c34ac6092e`
- A site admin must first turn the tools on: Atlassian Administration → Apps → Sites → *site* → Connected apps → Site Weather → Tools → **Enable tools**.
- Sign in when your client opens the Atlassian consent screen and pick the site. Every call runs as you, with your Jira permissions.
- Tool names may carry a suffix added by the Atlassian MCP server. Use whichever names your client lists.

## Tools

| Tool | Inputs | Use it to |
|---|---|---|
| `get-weather-risks` | `projectKey` (e.g. `RIV`), `days` (1–16, default 7) | List dated, unfinished work items whose work day breaks a weather limit, soonest first. |
| `check-work-item-weather` | `issueKey` | Check one work item: status, reasons, first clear day, and which blocked items a cascade move would also push. |
| `who-to-tell` | `issueKey` | The weather result plus the assignee and the teams to warn. |
| `reschedule-work-item` | `issueKey`, `newDate` (YYYY-MM-DD), `cascade` (true/false), `onlyItems` ("RIV-7, RIV-8") | Change the due date, comment why, and optionally push back blocked work. |

The project must have a job site set (Jira → Space settings → Site weather; called Project settings in older Jira). If a tool says it is not set, tell the user where to set it; do not guess a location.

## How to read results

- **Stop**: at least 19 of the 31 forecast runs break a stop limit (rain on fresh concrete, gusts for a crane). The job should move.
- **Caution**: at least 10 of 31 runs break a stop limit, or a "prepare" limit is hit (for example cold concrete: keep the date, plan blankets). Reason lines start with `Caution:` or `Prepare:`.
- **Clear**: no limit broken. **Unknown**: forecast data is missing for part of the shift; it is never reported as Clear.
- **Lead time**: 1–3 days out is reliable, 4–6 days likely (check again), 7+ days a trend only. Always say which one applies.
- Write dates exactly as the tools give them (they include the weekday). Never work out a weekday yourself; if you mention another date, give it as YYYY-MM-DD without a weekday.
- Quote the numbers the tool returns ("29 of 31 runs bring rain"). Never invent or round them into a percentage the tool did not give, and never add your own forecast.
- Forecast data: Open-Meteo (CC BY 4.0). Mention it when you quote forecast numbers in a written report.

## Workflow

1. **"What is at risk?"** → `get-weather-risks` with the project key and the number of days the user means (this week = 7). Summarise Stop items first, then Caution, with dates and the first clear slot.
2. **"Is this job OK?"** → `check-work-item-weather`. Give the status, the main reason, the lead-time tier and the first clear day.
3. **"Who should know?"** → `who-to-tell`. It returns the assignee and the teams with their members. If it says team info is unavailable, name the assignee and suggest opening the work item in Jira, where the panel lists the teams and can @mention the people the user ticks.
4. **Moving a job** (changes data; follow every step):
   1. Call `check-work-item-weather` first, even if you checked earlier. Things change hourly.
   2. Propose the first clear day it returns. If it says there is no clear slot in the next 6 days, say so and ask what the user wants; do not pick a date yourself.
   3. If the result lists blocked items a cascade would also push, show that list with each item's old and new date.
   4. Move only after the user agrees to a specific date. For a trend-only result (7+ days out), say the forecast will change and ask again before moving.
   5. Call `reschedule-work-item` with `newDate`. If the user agreed to push blocked items, set `cascade: true` and put exactly the keys they agreed to in `onlyItems`. Never set `cascade` without `onlyItems`: the tool then moves nothing and replies with the list of items that would move, so you can ask the user.
   6. Report what the tool says moved, and anything it says it could not move or did not move.

## Limits to respect

- Finished work items are never moved; the cascade goes at most 3 levels and 20 work items and never more than a year ahead. If the result lists items still clashing, pass that on; do not try to move them one by one without asking.
- Do not loop over a whole project moving jobs. Move one job at a time, each with its own agreement.
- Work types are guessed from the summary (pour, crane, roof, paint, asphalt, drone, scaffold) or set with a label such as `weather-crane_lift`. A work item that is not outdoor work is reported as such and cannot be moved with these tools.

## Examples

**User:** Which jobs in RIV are at risk from weather this week?
**You:** call `get-weather-risks` {projectKey: "RIV", days: 7} → "Two jobs should move. RIV-4 roofing (Fri 4 Dec, reliable): 29 of 31 runs bring rain and all 31 bring gusts over 20 mph; first clear day Sat 5 Dec. RIV-8 paving (Sun 6 Dec, reliable): rain in 30 of 31 runs; no clear slot in the next 6 days. One caution: RIV-9 drone survey (Mon 7 Dec, likely) …"

**User:** Move RIV-4.
**You:** call `check-work-item-weather` {issueKey: "RIV-4"} → "RIV-4 can move to Sat 5 Dec, the first clear day. That would also push RIV-7 drywall from 5 Dec to 6 Dec, because RIV-4 blocks it. Move RIV-4 to 5 Dec and push RIV-7?"
**User:** Yes, both.
**You:** call `reschedule-work-item` {issueKey: "RIV-4", newDate: "2026-12-05", cascade: true, onlyItems: "RIV-7"} → report the result.
