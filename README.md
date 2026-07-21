# tella-to-youtube

A universal agent skill that turns a confirmed [Tella](https://www.tella.com/) screen recording
into a published YouTube video: choose the video, grab its transcript, have your agent write a
title and description from the transcript, and upload to YouTube in 4K.

The logic lives in a plain [`SKILL.md`](./skills/tella-to-youtube/SKILL.md) plus one
dependency-light Python CLI, so it runs under **Claude Code, Claude Cowork, Codex, Cursor, or by
hand** — see [Install](#install).

Core path is just choose → generate → upload. A few optional add-ons (thumbnail, audio, track
splitting) only run when you ask.

## What it does

1. Choose and confirm a recent **Tella** recording, then grab its transcript.
2. Your agent generates a title + a description with timestamps from the transcript.
3. Upload to **YouTube** in 4K.

### Optional add-ons

- **Split tracks** — `tella split <video_id>` pulls the camera-only and screen-only tracks out
  separately (camera for Shorts, screen for everything else) into the recording's folder. No
  upload, just neatly organized files. Needs `ffmpeg`.
- **Thumbnail** — `thumbnail --title "..."` generates a single high-CTR 16:9 image with OpenAI's
  latest image model (`gpt-image-2`). The composition formula is adapted from the
  [SamurAIGPT "youtube-thumbnail" skill](https://github.com/SamurAIGPT/Generative-Media-Skills/blob/main/library/visual/youtube-thumbnail/SKILL.md)
  (that one routes through muapi; we call the OpenAI Images API directly). Needs `OPENAI_API_KEY`.
  Pass the result to `youtube upload --thumbnail`.
- **Audio enhancement** — `audio enhance <video>` runs the audio through an
  [Auphonic](https://auphonic.com/) preset and muxes it back with no video re-encode. Needs
  `ffmpeg`, `AUPHONIC_API_KEY`, and a preset (see below).

#### Auphonic presets

All the audio settings (loudness, adaptive leveler, denoise, output format, …) live in an
Auphonic **preset**, which you create once and reuse. Create one at Auphonic → **Presets → New
Preset**, then set `AUPHONIC_PRESET` to its UUID. See Auphonic's
[preset documentation](https://auphonic.com/help/web/preset.html) and this practical
[guide to Auphonic](https://www.buzzsprout.com/blog/auphonic-for-podcasters) for what the
algorithms do. Preset UUIDs are account-specific, so there's no shared default.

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
/plugin marketplace add tella-butler/tella-to-youtube
/plugin install tella-to-youtube-reviewed@tella-reviewed-skills
```

**Claude Cowork** — Settings → Capabilities → Plugins → add the marketplace (repo or local path),
then install **tella-to-youtube-reviewed**.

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

tella2yt tella list --limit 5                # choose from recent videos
tella2yt tella info <video_id>               # details incl. chapters
tella2yt tella transcript <video_id>         # plain-text transcript
tella2yt tella export <video_id> --resolution 4k --download
tella2yt tella download <video_id>           # download latest completed export
tella2yt tella split <video_id>              # separate camera-only + screen-only tracks (needs ffmpeg)

tella2yt youtube auth                        # OAuth consent (browser)
tella2yt youtube upload <file> --meta meta.json [--thumbnail thumb.png] --meta-out result.json
tella2yt youtube update-privacy <video_id> public

tella2yt thumbnail --title "..." [--subject "..."] --output thumb.png --crop-16x9   # optional (OpenAI)
tella2yt audio enhance <video> [--preset UUID]     # optional (Auphonic)
```
