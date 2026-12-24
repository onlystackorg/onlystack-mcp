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

## Things to ask

- "Which creators earned the most this week?"
- "Which of my creators are disconnected right now?"
- "Which tasks are still open?"

For a full report, ask for one or run `/onlystack:agency-report` in Claude Code.

## More

- [What it can read and change](https://docs.onlystack.com/assistant/reference/mcp-permissions/)
- [Connection problems](https://docs.onlystack.com/assistant/troubleshooting/mcp/)
- [Privacy policy](https://onlystack.com/privacy-policy)
- [Contact us](https://onlystack.com/contact)
