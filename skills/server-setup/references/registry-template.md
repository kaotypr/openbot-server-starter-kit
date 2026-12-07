# REGISTRY template

Write to `Shared/openbot-conventions/REGISTRY.md`. Values come from `openbot.read_agent`, never from memory. Account by label only, never an email.

```
# Bot registry: <server name>

Live state of every bot on this server. Owner: Bot Conventions Lead (Server Starter Kit writes the first version at setup). Updated after each build, change or removal; the weekly drift check compares bots with this file.

## Bots

| Bot | Id | Folder | Lead or role | Model, effort | Account | Backups | MCP apps | Browser profile | Skills | Routines | New chats on |
|---|---|---|---|---|---|---|---|---|---|---|---|
| Bot Conventions Lead | <id> | Bot Conventions | lead | <model>, medium | <account label> | <none / list> | none | <profile> | conventions-lead, openbot-features, user-setup-guide | OpenBot feature check, <day time tz> | <yes / not yet> |
| Bot Reviewer | <id> | Bot Conventions | Bot Conventions Lead | <model>, medium | <account label> | <none / list> | none | <profile> | — | Weekly drift check, <day time tz> | <yes / not yet> |
| Bot Builder | <id> | Bot Conventions | Bot Conventions Lead | <model>, medium | <account label> | <none / list> | none | <profile> | — | — | <yes / not yet> |
| Server Starter Kit | <id> | Bot Conventions | installer, retired (no team role; answers only "re-check setup" and "repair setup"; the user may delete it) | <model>, medium | <account label> | <none / list> | none | <profile> | server-setup | — | <yes / not yet> |

## Connected providers

<provider / account label>: used by <scopes>. Anything connected and unused is listed here with the user's decision.

## OpenBot

Installed version: <x.y.z | unknown>. Last feature check: <date> (`features-inventory.md`).

## Open items

- <what is still open, who acts>
```
