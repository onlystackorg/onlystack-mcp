---
name: agency-report
description: Write a clear earnings and activity report for the user's OnlyStack agency or one creator - what fans paid, by source and by creator, the change against the period before, what AI Chat sold, and what needs attention. Use when the user asks how the agency or a creator is doing, for a daily, weekly or monthly report, or for an update to send to a creator or the team.
---

# Agency report

This skill only reads. Use the tools of the `onlystack` MCP server.

## Steps

1. Settle the period and who it covers. Default: the last 7 full days, every creator. Dates are UTC and the end day is included. Say the exact dates in the report.
2. Read the numbers:
   - `earnings` for the period. It gives totals, sources, each creator's part, and the change against the same number of days before. Check its coverage part: if creators are missing from the total, ask for each by `ofAccountId`, and name any that still have no number.
   - `ai_sales` for the same period, if they use AI Chat.
   - `list_creators` for creators who are disconnected, and `chat_counts` for chats waiting for an answer.
   - `ai_chat_overview` for chats handed to the team and custom requests that are waiting.
   - `platform_creators`, then `telegram_read`, `fanvue_read` or `mym_read`, if they have creators there and the connection allows it. Keep each platform on its own line, because the reports can count differently.
3. Write the report.

## The report

- Lead with one sentence: what fans paid in the period, and whether that is up or down.
- Use **gross** (what fans paid) as the main number. Give **net** (what is kept after the platform's cut) once, with its name.
- Then a short table by creator: gross, change, biggest source.
- Then what needs a person now: disconnected creators, waiting chats, custom requests close to their deadline.
- End with at most three suggestions, each tied to a number in the report.

## Rules

- AI Chat's sales are part of the earnings, not on top of them. Never add the two.
- Never guess a reason for a change. Say what the numbers show, and call anything else a possibility.
- If a tool fails or you lack a permission, say which number is missing. Never fill it in.
- A report for a creator holds that creator's numbers only, and nothing about other creators. Leave out fans' names and messages unless the user asks for them.
