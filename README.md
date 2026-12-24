# OnlyStack for Claude

Connect Claude to your [OnlyStack](https://onlystack.com) agency workspace. Ask about your creators, earnings, chats, fans and team, and change settings if you allow it. It never sends a message to a fan and never makes a post.

This repo holds the Claude plugin: the connection and one skill. The MCP server itself is hosted by OnlyStack at `https://mcp.onlystack.com/mcp`.

## What you need

- An OnlyStack workspace with a Pro seat
- To sign in as the agency owner. Managers and chatters cannot connect an app

There is no API key to create or paste.

## Add it

**Claude on the web and desktop:** open [Connectors](https://claude.ai/customize/connectors), choose **Add custom connector**, paste the address below, keep OAuth and press **Add**.

```
https://mcp.onlystack.com/mcp
```

**Claude Code:** install the plugin.

```
/plugin marketplace add onlystackorg/onlystack-mcp
/plugin install onlystack@onlystack-mcp
```

Restart Claude Code, open `/mcp`, choose `onlystack` and sign in.

Either way, OnlyStack opens a **Connect** page. Check what Claude will be able to do and press **Allow**.

## The skill in the plugin

| Skill | What it does |
|---|---|
| `agency-report` | A report for your agency or one creator: what fans paid, by source, the change, and what needs a person now |

Ask in your own words, or run `/onlystack:agency-report` in Claude Code. The skill only reads. It comes with the plugin, not with the address alone.

## Things to ask

- "Which creators earned the most this week?"
- "Which of my creators are disconnected right now?"
- "How many chats are waiting for an answer?"
- "Which tasks are still open?"

## What it can reach

| Permission | Can you leave it out? |
|---|---|
| Read your connected creator accounts: chats, subscribers, earnings, posts and statistics | No |
| Read your OnlyStack account: creators, team and settings | No |
| Read your Telegram, Fanvue and MYM creators | Yes |
| Change your OnlyStack settings: AI Chat setup, scripts, automations, alerts, the calendar, tasks and your team | Yes |

Many changes come back as a preview first and are made only when you agree. Some run at once, such as adding a task or a fan note. The [tools reference](https://docs.onlystack.com/assistant/reference/mcp-tools/) says which.

No tool sends a message or a mass message, makes a post, or switches AI Chat on or off. AI Chat is OnlyStack's own feature that answers fans automatically. If you allow changes, this connection can change its settings and scripts, and so what it writes to fans.

## Your data

The plugin runs no code on your computer. Claude sends its requests to `mcp.onlystack.com`, and what it reads becomes part of your conversation with Claude. That can include fans' messages and earnings. You can disconnect it at any time in OnlyStack under Settings, **Connections**.

[Privacy policy](https://onlystack.com/privacy-policy)

## Help

- [Connect Claude, step by step](https://docs.onlystack.com/assistant/how-to/connect-claude/)
- [Connection problems](https://docs.onlystack.com/assistant/troubleshooting/mcp/)
- [Contact us](https://onlystack.com/contact)
