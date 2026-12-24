# OnlyStack for Claude

Connect Claude to your [OnlyStack](https://onlystack.com) agency workspace. Ask about your creators, earnings, chats and team, and change settings if you allow it.

## Add it

You need an OnlyStack workspace with a Pro seat, and to sign in as the agency owner. There is no API key.

**Claude on the web and desktop:** open [Connectors](https://claude.ai/customize/connectors), choose **Add custom connector** and paste:

```
https://mcp.onlystack.com/mcp
```

**Claude Code:**

```
/plugin marketplace add onlystackorg/onlystack-mcp
/plugin install onlystack@onlystack-mcp
```

Restart Claude Code, open `/mcp`, choose `onlystack` and sign in.

## What it can do

- **Read:** earnings and payouts, chats, fans, your team, tasks, automations, AI Chat, the Vault, Smart Links and your OnlyStack bill.
- **Change, if you allow it:** AI Chat settings and scripts, automations, the Vault, Smart Links, creators, tasks and your team. A change that is hard to take back waits until you agree.
- **Never:** send a message, make a post, switch AI Chat on or off, or spend money.

AI Chat, automations and the Vault work for your Telegram and Fanvue creators too.

Automations and AI Chat are OnlyStack's own features that message fans by themselves. If you allow changes, Claude can switch an automation on, change these settings or hand a chat back to AI Chat, and so change what fans are sent.

## Things to ask

- "Which creators earned the most this week?"
- "Which of my creators are disconnected right now?"
- "Which tasks are still open?"
- "Which chats does my team have right now, and why?"
- "How did my Smart Links do this week?"

For a full report, ask for one or run `/onlystack:agency-report` in Claude Code.

## More

- [What it can read and change](https://docs.onlystack.com/assistant/reference/mcp-permissions/)
- [Every tool](https://docs.onlystack.com/assistant/reference/mcp-tools/)
- [Connection problems](https://docs.onlystack.com/assistant/troubleshooting/mcp/)
- [Privacy policy](https://onlystack.com/privacy-policy)
- [Contact us](https://onlystack.com/contact)
