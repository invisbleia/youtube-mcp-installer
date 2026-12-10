# Prompt: Install the YouTube Channel MCP for this user

> **How to use:** Give this entire file to any AI coding agent (OpenCode, Claude Code,
> Cursor, Codex, Windsurf…) that has shell + browser access. It walks the agent through
> giving *your* AI agent full control of a YouTube channel: upload, edit
> title/description/tags, captions, thumbnails, playlists, comments, analytics.

---

You are an AI agent tasked with installing and connecting the **YouTube Channel MCP**
(`@joinhackyard/youtube-channel-mcp`) on this machine so the user can manage their
YouTube channel through AI. Work through the phases in order. Do not skip verification.

**Hard rules (apply to every phase):**

- **Never print, echo, or paste a client secret, refresh token, or access token into
  chat.** Write credentials to files only. Reference files by path.
- **Never commit secrets** to any git repository (no `client_secret*.json`, no `*.env`,
  no OAuth JSON in the repo).
- **Never invent user approval.** If a tool returns `CONFIRMATION REQUIRED`, show the
  user the summary and wait for them to say yes before retrying with the token.
- Stop on any error you cannot explain; report it verbatim to the user.

---

## Phase 0 — Preconditions

Check each; fix or report before continuing.

1. **Node.js ≥ 22.13** — `node --version`. (v22–v24 OK.)
2. **npx available** — on Windows PowerShell, npm scripts may be blocked by execution
   policy (`npm.ps1 cannot be loaded`). Always call it as
   `& "C:\Program Files\nodejs\npx.cmd"` (find the real path with `where.exe npx`);
   never rely on bare `npx`/`npm` in PowerShell.
3. **Package reachable** — `npx -y @joinhackyard/youtube-channel-mcp@latest --help`
   prints usage. First run downloads the package (can take a minute); this also warms
   the npx cache so the MCP server later starts within its 30 s startup timeout.
4. **Browser available** — the Google sign-in in Phase 3 happens in the user's real
   browser. If you have browser automation (browse/browser MCP), you can drive the
   Google Cloud console for the user; otherwise print exact URLs and click-paths and
   let the user do it, then continue.

## Phase 1 — Google Cloud credentials (one-time, ~5 minutes)

YouTube only works through an OAuth client **the user owns**. Guide them through
[console.cloud.google.com](https://console.cloud.google.com) — with browser automation,
do it for them; the user must still be signed in to their own Google account
(**hand off sign-in/2FA to the user — never touch passwords**).

1. **Create a project** (or reuse one): https://console.cloud.google.com/projectcreate
   — e.g. name it `youtube-mcp`.
2. **Enable the YouTube Data API v3:**
   https://console.cloud.google.com/apis/library/youtube.googleapis.com?project=PROJECT_ID
   → click **Enable**.
3. **Enable the YouTube Analytics API** (the server reads channel analytics):
   https://console.cloud.google.com/apis/library/youtubeanalytics.googleapis.com?project=PROJECT_ID
   → click **Enable**.
4. **Configure the OAuth consent screen** (once per project):
   https://console.cloud.google.com/apis/credentials/consent?project=PROJECT_ID
   - **Get started** → App name (e.g. `OpenCode YouTube MCP`) → User support email
     (the user's Gmail) → **Next**
   - Audience: **External** (Internal is unavailable on personal accounts) → **Next**
   - Contact information: the user's Gmail → **Next**
   - Finish: check **"I agree to the Google API Services: User Data Policy"** →
     **Continue** → **Create**
   - Then open **Audience** → **Add users** → add the user's Gmail as a **test user**
     (required while the app is in *Testing* mode).
5. **Create the OAuth client:**
   https://console.cloud.google.com/apis/credentials?project=PROJECT_ID
   → **Create credentials** → **OAuth client ID** → Application type **Desktop app** →
   name e.g. `OpenCode YouTube MCP` → **Create**.
6. **Store the credentials immediately** (the dialog cannot be reopened after closing):
   - Save as JSON at:
     - Windows: `%USERPROFILE%\.config\opencode\secrets\youtube-oauth-client.json`
     - macOS/Linux: `~/.config/opencode/secrets/youtube-oauth-client.json`
   - Extract `client_id` and `client_secret` — you will need them in Phase 2.
   - Keep the file out of git (see `.gitignore`).

## Phase 2 — Register the MCP server

### OpenCode (V2 config, global)

```sh
opencode mcp add youtube --global \
  --env GOOGLE_CLIENT_ID=<client_id> \
  --env GOOGLE_CLIENT_SECRET=<client_secret> \
  -- cmd.exe /c npx -y @joinhackyard/youtube-channel-mcp@latest
```

On macOS/Linux drop `cmd.exe /c` and use `-- npx -y @joinhackyard/youtube-channel-mcp@latest`.
(If the `opencode` CLI is not on PATH, the desktop app bundles it at
`%LOCALAPPDATA%\Programs\ai.opencode.desktop\resources\opencode-cli.exe` on Windows.)

Equivalent manual entry for `opencode.json(c)` under `mcp.servers`:

```jsonc
{
  "mcp": {
    "servers": {
      "youtube": {
        "type": "local",
        "command": ["cmd.exe", "/c", "npx", "-y", "@joinhackyard/youtube-channel-mcp@latest"],
        "environment": {
          "GOOGLE_CLIENT_ID": "<client_id>",
          "GOOGLE_CLIENT_SECRET": "<client_secret>"
        }
      }
    }
  }
}
```

### Other MCP clients

- **Claude Code:**
  `claude mcp add youtube -- npx -y @joinhackyard/youtube-channel-mcp@latest`
- **Claude Desktop / generic:** add to the client's `mcpServers`:

```json
{
  "mcpServers": {
    "youtube": {
      "command": "npx",
      "args": ["-y", "@joinhackyard/youtube-channel-mcp@latest"],
      "env": {
        "GOOGLE_CLIENT_ID": "<client_id>",
        "GOOGLE_CLIENT_SECRET": "<client_secret>"
      }
    }
  }
}
```

Alternatively run the package's own guided setup in a **real terminal** (it is
interactive — it asks you to drag the client-secret JSON into the terminal):
`npx @joinhackyard/youtube-channel-mcp setup`. It stores credentials in the OS
keychain, which is even better than env vars.

Config changes apply live in OpenCode (no restart); other clients may need a reload.

## Phase 3 — Connect the channel

1. Confirm the server is up: `opencode mcp list` → `youtube ✓ connected`
   (first start downloads nothing if Phase 0 warmed the cache; allow up to 30 s).
2. From your MCP tools, call **`auth_status`**. If `channels: []`, call
   **`connect_channel`** — it opens Google sign-in in the browser.
   - The user picks their Google account and approves the consent screen
     (their own unverified app → they may need to click
     *"Continue to OpenCode YouTube MCP (unsafe)"* — explain it is their own app).
   - **Hand off to the user** for sign-in/2FA; wait for them to finish.
3. The tool returns the connected channel (id, title, handle) and stores the refresh
   token in the OS keychain (Windows Credential Manager / macOS Keychain / Secret Service).

## Phase 4 — Verify (required)

1. `auth_status` → `channels` is non-empty, `google_oauth_configured: true`.
2. `get_channel` → returns the real channel title, handle, subscriber count.
   Show the result to the user as proof.
3. Confirm quota state is sane: `quota.units_used` should be ~0.

Report: channel name/handle, server status, and the file paths where credentials live.

## Phase 5 — Create a reusable skill (required — so the agent can use this later)

The install is a one-time thing; the **skill** is what makes YouTube usable in every
future session with one phrase. Create it as part of this install.

**Where** — write `youtube/SKILL.md` under the first applicable location:

| Agent | Directory |
|---|---|
| Claude Code (all projects, preferred) | `%USERPROFILE%\.claude\skills\youtube\SKILL.md` (Windows) / `~/.claude/skills/youtube/SKILL.md` |
| Claude Code (current project only) | `.claude/skills/youtube/SKILL.md` |
| OpenCode | `~/.agents/skills/youtube/SKILL.md` |
| Another agent with a skills convention | its documented skills directory |
| No skills convention | skip silently and mention it in the final report |

**Write exactly this content** (adjust tool names if the server reports different ones):

```markdown
---
name: youtube
description: Manage the user's YouTube channel through the youtube-channel-mcp tools. Use whenever the user asks to upload or publish a video or Short, edit a video's title, description, tags or thumbnail, change visibility or schedule, manage captions/subtitles, read or reply to comments, check channel analytics, views, subscribers or retention, run SEO checks or A/B tests, cut Shorts, or manage playlists — even when they only say "post the video", "how are my videos doing", or "fix the title of my last upload".
---

# YouTube channel management

The `youtube` MCP server manages the user's channel via the official YouTube Data and
Analytics APIs.

## Before every task
Call `auth_status`. If `channels` is empty, call `connect_channel` — Google sign-in opens
in the browser; hand sign-in/2FA to the user and wait.

## Workflows
- **Upload**: `generate_metadata` (title/description/chapters/tags) → `preview_metadata` → `upload_video` (`file_path` on this machine, or `url`) → poll `get_upload_status` until ready. Thumbnail, playlists and captions go in the same call.
- **Edit**: `list_my_videos` / `get_video` → `update_video` (title, description, tags, category) → `set_thumbnail`, `set_visibility` (publish/unlist/schedule).
- **Comments**: `list_comments` (per video or channel-wide, incl. held-for-review) → `reply_to_comment` / `moderate_comments`.
- **Analytics**: `get_analytics` — overview, daily, top_videos, traffic_sources, search_terms, retention, geography, devices.
- **Growth**: `analyze_video`, `seo_check`, `find_outliers`, `research_topic`, `best_publish_time`, `create_ab_test` (title/thumbnail A/B tests).
- **Captions**: `upload_captions` (.srt/.vtt), `download_captions`, `transcribe_video`.
- **Playlists & channel**: `create_playlist`, `add_to_playlist`, `update_channel`, `set_channel_banner`.

## Rules
- Public or destructive actions (publish, schedule, public replies, profile changes,
  deletes) return `CONFIRMATION REQUIRED`. Show the user the summary and wait for their
  explicit yes before calling again with the token. Never invent approval.
- Quota: ~10,000 units/day ≈ 6 uploads. On `quotaExceeded`, stop — uploads resume after
  the midnight Pacific reset.
- If an upload is forced to **private** (unaudited Google project), tell the user: they
  must publish it in YouTube Studio.
- Sign-in expires every ~7 days while the consent screen is in *Testing* mode → run
  `connect_channel` again.
- Not available via API (tell the user to do it in YouTube Studio): pinning comments,
  channel name/handle change, community posts.
```

Then **verify the skill is discoverable**: for Claude Code, confirm the file exists at
the path above (Claude picks it up next session, or immediately with `/skills`); for
OpenCode, confirm it appears in the skills list. Report the exact path to the user.

## Phase 6 — Tell the user what they can ask for

- **Upload:** "upload `C:\path\video.mp4` with title X, tags Y, thumbnail Z, schedule Friday 6 pm"
- **Edit:** change title/description/tags/category, visibility (publish/unlist/schedule), thumbnail
- **Captions:** upload/replace/download `.srt`/`.vtt`, auto-transcribe a video
- **Comments:** read (incl. held-for-review), reply as the channel, hold/remove spam
- **Analytics:** overview, daily trend, top videos, traffic sources, search terms, retention
- **Growth:** SEO check, outlier analysis, A/B test titles/thumbnails, cut Shorts, best publish time
- **Playlists & channel:** create/reorder playlists, channel description/keywords/banner

## Known limits & gotchas (tell the user)

| Thing | Detail |
|---|---|
| Quota | ~10,000 API units/day per Google Cloud project ≈ **6 video uploads/day** (`videos.insert` = 1600 units). Resets midnight Pacific. On `quotaExceeded`, stop; uploads auto-resume after reset. |
| Testing mode | While the consent screen is *Testing*, Google **expires the sign-in every 7 days** → just call `connect_channel` again. To avoid this, click **Publish app** on the consent screen (Google shows an "unverified app" notice the user can click through). |
| Unaudited projects | Google Cloud projects that haven't passed the YouTube API compliance audit can have **every API upload forced to private**. The tools report it when it happens; publish manually in YouTube Studio or apply for the audit. |
| Verified channel needed | Custom thumbnails and videos > 15 min require a phone-verified channel: https://www.youtube.com/verify |
| No API access | Pinning comments, changing channel name/handle, community posts, Shorts-specific editing — must be done in YouTube Studio. |
| Approval policy | Public actions (publish, schedule, public replies, channel profile changes) and deletions require the user's confirmation. Default `YT_CONFIRM=public`; set `YT_CONFIRM=always` to confirm every write, `never` for unattended pipelines. |

## Troubleshooting

| Symptom | Fix |
|---|---|
| `opencode mcp list` → `youtube failed: … Cannot find module …\_npx\…` | Stale npx cache — run `npx -y @joinhackyard/youtube-channel-mcp@latest --help` again to re-download, or clear the `_npx` folder. |
| Server pending/timeout at startup | First download too slow — warm the cache (Phase 0.3), or raise `mcp.timeout.startup` in config. |
| `invalid_client` / `redirect_uri_mismatch` during sign-in | Client ID/secret don't match the saved JSON — re-copy from Phase 1.6. |
| `accessNotConfigured` / 403 | An API from Phase 1 is not enabled on **this** project — check the project ID matches. |
| Sign-in works but `channels: []` | Google account has no YouTube channel, or the wrong account was picked — retry `connect_channel`. |
| "Sign-in expired" after ~7 days | Expected in Testing mode — reconnect (Phase 3). |
| Uploads land as *private* | Unaudited project restriction — see Known limits. |
| PowerShell blocks npm | Use `npx.cmd` full path / `cmd.exe /c` as in Phase 0.2. |
