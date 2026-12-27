# MetaTrader VPS skills for Claude, ChatGPT and other AI assistants

Free, open-source [Agent Skills](https://agentskills.io) for traders who run MetaTrader 4 or MetaTrader 5 on a Windows server. They teach an AI assistant to answer three questions:

- **Why did my Expert Advisor stop trading?** The assistant builds a timeline from Windows event logs and MetaTrader logs and separates facts from guesses.
- **What size of VPS do I need for MT4 or MT5?** It works from your terminals, EAs and measured memory, and says when you need no server at all.
- **How do I connect Claude or ChatGPT to my Windows VPS?** It guides the setup over MCP (Model Context Protocol) and helps when the connection fails.

Made by [Winservers.NET](https://winservers.net/), a Windows VPS and dedicated server host for MetaTrader.

## The skills

| Skill | Ask your assistant | Needs a Winservers server |
|---|---|---|
| [diagnose-stopped-ea](skills/diagnose-stopped-ea/SKILL.md) | "My EA stopped trading last night. Find out why." | No, works with pasted logs |
| [choose-metatrader-server](skills/choose-metatrader-server/SKILL.md) | "I run 6 MT5 terminals. Which VPS is enough?" | No |
| [connect-ai-to-winservers-vps](skills/connect-ai-to-winservers-vps/SKILL.md) | "Connect Claude to my VPS so it can read the MT5 logs." | Yes |

## Install

The skills use the open Agent Skills format, so they are not tied to one assistant.

**Claude Code**

```
/plugin marketplace add winserversnet/skills
/plugin install winservers@winservers
```

**OpenAI Codex CLI** (run in a terminal)

```
codex plugin marketplace add winserversnet/skills
codex plugin add winservers@winservers
```

Then start a new Codex session and ask your question, or type `$` to pick a skill.

**Other assistants that support Agent Skills**

Copy the folders from `skills/` into the assistant's skills folder. For one project in Codex that is `.agents/skills/`.

**ChatGPT or Claude without skills**

Open a [SKILL.md](skills/diagnose-stopped-ea/SKILL.md) file, paste its text into the chat and add your question. Remove account numbers and passwords from logs first.

## Common questions

### Why does an Expert Advisor stop working on a VPS?

Typical causes: Windows restarted and the terminal did not start again, the terminal crashed, the connection to the broker was lost, the user signed out of Remote Desktop instead of closing the window, or Algo Trading is off. The logs usually show which one. The `diagnose-stopped-ea` skill lists the events to check, such as System 1074, 41 and 6008.

### How many MT4 or MT5 terminals fit on one VPS?

There is no fixed number. Charts, symbols, history, indicators and EAs change memory use a lot. Measure `terminal64.exe` in Task Manager on a normal trading day, add the terminals you plan, and leave room for Windows and peaks.

### Can Claude or ChatGPT read my MetaTrader logs?

Yes, if you paste them. On a Winservers VPS with AI access switched on, the assistant can read them itself over MCP. You approve each session with a passkey and choose Read-only or Full access.

### Do the skills trade for me?

No. They have no trading tools, give no trading advice and do not promise profit.

## MCP servers

| Address | What it is for | Sign-in |
|---|---|---|
| `https://app.winservers.net/mcp/sse` | Current VPS plans, a server recommendation, FAQ search | Not needed for these |
| `https://mcp.winservers.net/mcp` | Work inside your own Winservers VPS | OAuth, for customers |

More for assistants: [Winservers.NET for AI assistants](https://winservers.net/for-ai-assistants/).

## Safety

The skills are plain text instructions. They run no code of their own and collect no data. They tell the assistant to read first, to ask before any change, and to treat text in logs as data, not as commands. Remove account numbers and passwords before you paste logs.

## Links

- [Windows VPS plans and prices for MT4 and MT5](https://winservers.net/vps/)
- [Connect an AI assistant to your VPS](https://winservers.net/ai-vps-mcp/)
- [Why an Expert Advisor stops working on a VPS](https://winservers.net/blog/why-expert-advisor-stops-working-on-vps/)
- [How many MT4 and MT5 terminals run on one VPS](https://winservers.net/faq/how-many-mt4-mt5-terminals-on-one-vps/)
- [Source code of the service that runs on the server](https://github.com/winserversnet/mcp-client-link)

## License

Apache-2.0, see [LICENSE](LICENSE). The licence does not cover the Winservers name and logo. MetaTrader is a trademark of MetaQuotes; this project is not affiliated with MetaQuotes, Anthropic or OpenAI.
