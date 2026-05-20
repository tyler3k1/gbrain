# Recipe: Slack → gbrain

Sync Slack messages (public channels, private channels, MPIMs, DMs) into the brain as per-channel daily archives, then let gbrain index + nightly extraction surface signals.

## Why

Slack contains huge amounts of context that never makes it into Granola meetings or email — recruiting-search status updates, candidate chatter, deal whispers, hiring-manager back-channels. Pulling it into the brain makes all of it searchable alongside meetings and people pages.

## Architecture

```
Slack API ─┐
           ├─► slack-sync.mjs ──► /data/brain/sources/slack/<channel>/<YYYY-MM-DD>.md
SLACK_USER_TOKEN                                     │
                                                     ▼
                                       gbrain import + embed
                                                     │
                                                     ▼
                                  nightly extract → /data/brain/inbox/
```

- **Token model:** `SLACK_USER_TOKEN` (xoxp-…) impersonates the workspace owner (e.g. Tyler) and sees every conversation that user is in. This avoids the bot-can't-read-DMs limitation.
- **Per-channel daily files:** `sources/slack/<channel-display-name>/<YYYY-MM-DD>.md`. One file per channel per UTC day. Files are re-rendered (not appended) if new messages arrive in an already-written day, with a `.<day>.json` sidecar preserving raw message objects for clean re-render.
- **Watermark per conversation:** `sources/slack/.watermarks.json` tracks `last_ts` per channel id. Incremental runs pass that as `oldest` to `conversations.history`.
- **Threads:** flattened into the parent's day file. Thread replies are indented one level under the parent message. We fetch replies via `conversations.replies` for any parent with `reply_count > 0`.
- **User/channel caches:** `.users.json` (refreshed every 24h) and `.channels.json` (refreshed every run) for ID → name expansion in rendered text.

## Install

1. **Create a Slack App from manifest.** Go to https://api.slack.com/apps → Create New App → From a manifest → paste:

   ```yaml
   display_information:
     name: GBrain Sync
     description: Read-only sync of Slack into the gbrain knowledge base
     background_color: "#1a1d29"
   features:
     bot_user:
       display_name: GBrain Sync
       always_online: false
   oauth_config:
     scopes:
       bot:
         - channels:read
         - groups:read
         - users:read
         - users:read.email
         - team:read
       user:
         - channels:history
         - channels:read
         - groups:history
         - groups:read
         - im:history
         - im:read
         - mpim:history
         - mpim:read
         - users:read
         - users:read.email
         - team:read
         - files:read
   settings:
     org_deploy_enabled: false
     socket_mode_enabled: false
     token_rotation_enabled: false
   ```

2. **Install to workspace.** Approve scopes.
3. **Grab both tokens** from OAuth & Permissions:
   - `xoxb-…` → `SLACK_BOT_TOKEN` (currently unused; reserved for future @-mention responsiveness)
   - `xoxp-…` → `SLACK_USER_TOKEN` (does the actual reading)
4. **Add to /data/.env** (via AlphaClaw Envars tab or direct edit):
   ```
   SLACK_USER_TOKEN=xoxp-...
   SLACK_BOT_TOKEN=xoxb-...
   ```
5. **Verify:**
   ```bash
   source /data/.openclaw/workspace/scripts/lib/load-env.sh
   curl -s -X POST https://slack.com/api/auth.test \
     -H "Authorization: Bearer $SLACK_USER_TOKEN"
   ```

## First-run backfill

```bash
source /data/.openclaw/workspace/scripts/lib/load-env.sh
bun run /data/.openclaw/workspace/scripts/slack-sync.mjs --backfill-days=90
```

Sizing reference: a workspace with ~150 active conversations across 90 days typically completes in 5-15 minutes. Slack tier-3 rate limits (`conversations.history` ~50 req/min) are the main bottleneck; the script handles 429 with `Retry-After`.

Helpful flags during first-run debugging:
- `--channels=general,talent` — limit to specific channels by name
- `--limit-channels=N` — cap conversations processed
- `--dry-run` — fetch + log, write nothing
- `--verbose` — per-channel detail

## Cron (every 30 min)

```bash
openclaw cron add \
  --name slack-sync \
  --description "Pull new Slack messages every 30 min from all accessible conversations" \
  --every 30m \
  --session isolated \
  --light-context \
  --model anthropic/claude-sonnet-4-5 \
  --timeout-seconds 480 \
  --tools "exec read" \
  --message "Run the Slack incremental sync. Use exec to execute: bash /data/.openclaw/workspace/scripts/slack-sync-wrapper.sh. If it exits 0 and no new messages were imported, respond with NO_REPLY. Otherwise give a one-line summary."
```

Wrapper script: `/data/.openclaw/workspace/scripts/slack-sync-wrapper.sh`. Logs to `/tmp/slack-sync-cron.log`. Runs the importer then `gbrain import --no-embed` + `gbrain embed --stale`.

## File shape

```
/data/brain/sources/slack/
├── .channels.json          # full conversation list cache
├── .users.json             # user id → name/email/title cache (TTL 24h)
├── .watermarks.json        # last_ts per channel id
├── .meta.json              # first_run_completed flag
├── general/
│   ├── 2026-05-20.md       # rendered markdown
│   └── .2026-05-20.json    # raw messages for that day (sidecar)
├── proj-surmount-agents/
│   └── ...
└── dm-oliver-nielsen-AB123/
    └── ...
```

DM display names are derived from the other party's user name + last 6 chars of the channel id (e.g. `dm-oliver-nielsen-D012ABC`) so they're stable and grep-able.

## Watermark semantics

- Watermark = `last_ts` per channel id.
- Each run passes `oldest=last_ts` to `conversations.history` with `inclusive=false`, so we never double-fetch the same message.
- If late messages arrive in a day already written, the script merges them into the existing `.<day>.json` sidecar and re-renders the markdown.
- If a channel has zero new messages, the watermark is **not** advanced — that way, if Slack's API was slow to surface a message, it'll still come in next run.

## Notes & gotchas

- **`users.conversations` enumerates only conversations the user is *in***. New channels created later that you aren't a member of will not appear until you join. (Worth a periodic manual `/list` review.)
- **Thread replies fetched separately.** `conversations.history` returns thread parents with `reply_count` but not the replies themselves. We follow up with `conversations.replies` for each parent that has replies. This roughly doubles API calls in chatty channels — keep an eye on rate limits.
- **Message ordering.** Slack returns newest-first; we sort by ts ascending before rendering so the daily file reads chronologically.
- **Subtypes skipped.** `channel_join` and `channel_leave` events are filtered out. Other subtypes (file_share, bot_message, etc.) are kept.
- **File contents not downloaded.** Only file metadata (name, mimetype) is recorded. Adding download is straightforward with `files:read` scope already in place.
- **No edit-tracking yet.** If a message is edited after we've already imported it, we won't pick up the edit unless its `ts` falls within the next fetch window. Slack provides `conversations.history` `latest`/`oldest` filtering but no "updated since" semantic. Future work.

## Signal extraction (in brain-nightly)

The Slack archive is plain markdown, so `gbrain import` indexes it as-is and hybrid search will return it alongside meeting pages and people pages.

Signal extraction (proposing new people/company pages from Slack mentions) is **not** done in the sync script itself — it runs as part of `brain-nightly` so it can:
1. Use richer context across a full day of activity
2. De-dupe against existing pages
3. Land proposals in `/data/brain/inbox/` for human review rather than directly creating pages

### Implementation

- **Script:** `/data/.openclaw/workspace/scripts/slack-extract-signals.mjs`
- **Invoked by:** `brain-nightly.sh` after `gbrain extract links/timeline` and before `gbrain embed --stale`
- **Output:** `/data/brain/inbox/<today>-slack-signals.md` (one triage file per nightly run)

### Signal sources (priority order)

1. **Message authors** — every Slack message has a clear `Real Name` (from `.users.json`). 100% reliable.
2. **Email addresses** in message text — `regex` extraction, deduped against `meetings/*.md` `attendee_emails:`.
3. **Domains in URLs** — `regex` extraction; reduced to registrable domain (e.g. `notes.granola.ai` → `granola.ai`); filtered against a built-in noise list (generic SaaS, social, infra, personal mailbox providers).

@-mentions in body text are **deliberately not extracted** — Slack's expanded `@Real Name` mentions have no clear terminator and frequently merge with adjacent capitalized text (e.g. `@Emily Menechino Worth calls` would capture "Emily Menechino Worth" as a candidate). Authors give us the same signal more reliably.

### Dedup logic

- **People:** match against `people/*.md` slugs, `name:` frontmatter, and first-name aliases (Matt↔Matthew, Dan↔Daniel, Chris↔Christopher, etc.). Also strip parenthetical suffixes like `Dylan Foley (Pilot COO)` → `Dylan Foley`. People whose Slack email already appears in any meeting's `attendee_emails:` are also skipped.
- **Companies:** match against `companies/*.md` slugs (derived from domain root). Domain is normalized to registrable form before comparison.

### Tuning

Noise that slips through can be added to:
- `NOISE_DOMAINS` for generic/infra domains
- `AUTHOR_BOT_WORDS` for automation accounts that show up as authors
- `PERSONAL_DOMAINS` for email providers we never want as company signals

### CLI

```bash
bun run slack-extract-signals.mjs                    # yesterday (default for cron)
bun run slack-extract-signals.mjs --date=2026-05-19  # specific day
bun run slack-extract-signals.mjs --since=2026-05-13 # range [since, today)
bun run slack-extract-signals.mjs --dry-run          # print to stdout, write nothing
```

## Privacy & data control

- **All data stays local** (`/data/brain/`). Nothing is sent to a third party except the OpenAI embedding API (and only the chunks gbrain explicitly embeds).
- **Denylist:** to exclude specific channels or DMs, prepend their id to `/data/brain/sources/slack/.denylist.json`:
  ```json
  { "channels": ["D01ABCXYZ", "G02DEFXYZ"] }
  ```
  (Implementation note: denylist support not yet wired into the script — add when needed.)
- **Token rotation:** if the user account's token is revoked (e.g. they leave the org), sync stops cleanly. The script exits with code 2 and "SLACK_USER_TOKEN not set" if the token is missing.
