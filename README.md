# youtube-mcp-installer

Give **[`prompt.md`](prompt.md)`** to any AI coding agent (OpenCode, Claude Code, Cursor,
Codex, Windsurf…) and it will install and connect the
[youtube-channel-mcp](https://github.com/joinhackyard/youtube-channel-mcp) server for
you — full YouTube channel control from AI:

- 📤 **Upload** videos/Shorts with title, description, tags, thumbnail, playlists, captions — or schedule them
- ✏️ **Edit** existing videos (title/description/tags/category/visibility/thumbnail)
- 💬 **Comments** — read, reply as the channel, moderate spam
- 📊 **Analytics** — views, retention, traffic sources, search terms, best publish time
- 🧪 **A/B test** titles & thumbnails, SEO checks, auto-cut Shorts, transcribe captions

## Usage

1. Start any AI agent with shell + browser access.
2. Paste the contents of `prompt.md` (or point the agent at this repo).
3. Let it work through the phases — you'll only touch the browser for Google sign-in.

The agent handles: Node check → Google Cloud project (APIs + OAuth consent + Desktop
client) → MCP registration (OpenCode / Claude Code / Claude Desktop) → channel
sign-in → live verification → **creates a `youtube` skill** so future sessions can
use YouTube with one phrase ("upload this video", "how are my videos doing").

## What gets installed

| Piece | Where |
|---|---|
| MCP server `@joinhackyard/youtube-channel-mcp` | npx (no global install) |
| Google OAuth client (Desktop app) | `~/.config/opencode/secrets/youtube-oauth-client.json` |
| Refresh token | OS keychain (Credential Manager / Keychain / Secret Service) |
| MCP registration | your agent's config (`opencode.json`, `.mcp.json`, …) |

**No secrets live in this repository** — every user creates their own Google OAuth
client during install.

## Requirements

- Node.js ≥ 22.13
- A Google account with a YouTube channel
- An AI agent with shell access (browser access recommended, for the Google Cloud steps)

## Known limits

- ~10,000 API units/day ≈ **6 uploads/day** (resets midnight Pacific)
- Consent screen in *Testing* mode → sign-in expires **every 7 days** (reconnect, or Publish the app)
- Unaudited Google Cloud projects may have uploads **forced to private**
- Custom thumbnails / videos > 15 min need a phone-verified channel
- Not available via API: pinning comments, channel name/handle change, community posts

Full detail incl. troubleshooting table: see [`prompt.md`](prompt.md).

## License

MIT — this repo only contains the install guide. The MCP server itself is MIT-licensed
by [Hackyard](https://hackyard.org); not affiliated with YouTube or Google.
