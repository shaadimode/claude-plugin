# ShaadiMode plugin for Claude

The ShaadiMode connector (`https://mcp.shaadimode.com/mcp`) plus two skills:

- `shaadimode-couple` — run your wedding: invitations, save-the-dates, films, guests and replies, WhatsApp, seating (also from a paper list), rooms and cars, the wedding day, trial room and decor pictures, Photo Booth, the team.
- `shaadimode-invite-maker` — run an invite-maker studio: orders, designs and credits, films, previews, clean downloads.

The connector already tells Claude how to work with ShaadiMode when you connect it, so the skills are optional — they
add the longer guide for Claude Code and Cowork.

## Install

- **claude.ai**: Customize → Connectors → Add custom connector → `https://mcp.shaadimode.com/mcp`. To add a skill:
  Settings → Capabilities → Skills → upload `shaadimode-couple.zip` or `shaadimode-invite-maker.zip`.
- **Claude Code**: `/plugin install shaadimode --marketplace shaadimode/claude-plugin` (connector + both skills), then `/mcp` to sign in. Or only the connector: `claude mcp add --transport http shaadimode https://mcp.shaadimode.com/mcp`.
  Without the plugin: copy `skills/*` into `~/.claude/skills/`.

Sign in with your ShaadiMode account. Nothing is sent to guests and no credits are used without your confirming on
shaadimode.com. Help: https://shaadimode.com/mcp — company: Clazro Technology Private Limited.
