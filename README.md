# tella-to-youtube

A universal agent skill that turns your latest [Tella](https://www.tella.com/) screen recording
into a published YouTube video: grab the video + transcript from Tella, have your agent write a
title and description from the transcript, and upload to YouTube in 4K.

The logic lives in a plain [`SKILL.md`](./skills/tella-to-youtube/SKILL.md) plus one
dependency-light Python CLI, so it runs under **Claude Code, Claude Cowork, Codex, Cursor, or by
hand** — see [Install](#install).

No thumbnails, no A/B tests, no audio processing — just grab → generate → upload.

## What it does

1. Grab the latest **Tella** recording + transcript.
2. Your agent generates a title + a description with timestamps from the transcript.
3. Upload to **YouTube** in 4K.

Optional: `tella split <video_id>` pulls the camera-only and screen-only tracks out separately
(camera for Shorts, screen for everything else) into the recording's folder — no upload, just
neatly organized files. Needs `ffmpeg`.

## Setup

Run the interactive wizard once — it installs the Google libraries, stores your Tella API key,
copies your Google `client_secrets.json`, and runs the YouTube OAuth flow:

```bash
python3 skills/tella-to-youtube/scripts/tella2yt.py setup
```

Check it anytime with `doctor`:

```bash
python3 skills/tella-to-youtube/scripts/tella2yt.py doctor
```

You'll need a **Tella API key** (Tella → Settings → API) and a Google **OAuth Desktop client**
with **YouTube Data API v3** enabled (Google Cloud Console → Credentials → download
`client_secrets.json`). Config is kept in `~/.config/tella-to-youtube/`.

## Install

Same repo, pick your agent.

**Claude Code**
```
/plugin marketplace add TomGranot/tella-to-youtube
/plugin install tella-to-youtube@tella-skills
```

**Claude Cowork** — Settings → Capabilities → Plugins → add the marketplace (repo or local path),
then install **tella-to-youtube**.

**Codex / Cursor** — no plugin system; they read [`AGENTS.md`](./AGENTS.md), which points at
`SKILL.md`. Clone the repo into (or beside) your project.

**By hand** — symlink the skill folder into wherever your agent looks for skills:
```bash
ln -s "$(pwd)/skills/tella-to-youtube" ~/.claude/skills/tella-to-youtube
```

## CLI reference

```
tella2yt setup                               # interactive first-run wizard
tella2yt doctor                              # check deps + config

tella2yt tella latest                        # newest video
tella2yt tella list --limit 5                # recent videos
tella2yt tella info <video_id>               # details incl. chapters
tella2yt tella transcript <video_id>         # plain-text transcript
tella2yt tella export <video_id> --resolution 4k --download
tella2yt tella download <video_id>           # download latest completed export
tella2yt tella split <video_id>              # separate camera-only + screen-only tracks (needs ffmpeg)

tella2yt youtube auth                        # OAuth consent (browser)
tella2yt youtube upload <file> --meta meta.json --meta-out result.json
tella2yt youtube update-privacy <video_id> public
```
