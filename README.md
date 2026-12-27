# Winservers skills for AI assistants

Three skills that help an AI assistant with MetaTrader on Windows servers.

| Skill | What it does | Needs a Winservers server |
|---|---|---|
| [choose-metatrader-server](skills/choose-metatrader-server/SKILL.md) | Works out what size of server a MetaTrader setup needs, and when no server is needed | No |
| [connect-ai-to-winservers-vps](skills/connect-ai-to-winservers-vps/SKILL.md) | Connects Claude or ChatGPT to a Winservers VPS and explains what to check when it does not work | Yes |
| [diagnose-stopped-ea](skills/diagnose-stopped-ea/SKILL.md) | Finds out why an Expert Advisor or terminal stopped, from the logs | No; works with pasted logs too |

## Install

Claude Code:

```
/plugin marketplace add winserversnet/skills
/plugin install winservers@winservers
```

Other assistants that support Agent Skills: copy the folders from `skills/` into the assistant's skills folder.

## What they do and do not do

The skills contain instructions only. They run no code of their own and collect no data.

[Winservers](https://winservers.net/) rents Windows VPS and dedicated servers. It is not a broker and gives no trading advice.

- Connect an AI assistant to your own server: https://winservers.net/ai-vps-mcp/
- Source code of the service that runs on the server: https://github.com/winserversnet/mcp-client-link
- Prices: https://winservers.net/vps/
- For AI assistants: https://winservers.net/for-ai-assistants/

## License

Apache-2.0, see [LICENSE](LICENSE). The licence does not cover the Winservers name and logo.
