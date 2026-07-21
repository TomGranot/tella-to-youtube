---
name: tella-to-youtube
description: Choose a video from Tella, generate a title + description from its transcript, and upload it to YouTube in 4K. Pulls the recording + transcript automatically. No thumbnails, no A/B tests, no distribution — just choose, generate, upload. Use when the user says "upload video", "upload to youtube", "tella to youtube", or "/tella-to-youtube-reviewed:tella-to-youtube".
---

# Tella → YouTube

A minimal **choose → generate → upload** pipeline. It fetches a recording you confirm from Tella,
writes a title and description from the transcript, and uploads to YouTube. Nothing else.

All Tella and YouTube operations go through one CLI: `scripts/tella2yt.py`
(referred to below as `tella2yt`).

## First run: interactive setup

Before the first real upload, the tool needs a Tella API key and Google OAuth
credentials. **Check whether setup has been done** by running:

```bash
python3 scripts/tella2yt.py doctor
```

If `TELLA_API_KEY`, `client_secrets.json`, or `youtube.token` show as missing,
walk the user through setup. You have two options:

1. **Let the CLI drive it** (best when the user has a terminal): tell them to run
   `python3 scripts/tella2yt.py setup` — an interactive wizard that installs
   dependencies, stores the Tella key, copies their Google `client_secrets.json`,
   and runs the browser OAuth flow.
2. **Drive it yourself** with `AskUserQuestion`: ask for the Tella API key and the
   path to their `client_secrets.json`, then run the individual steps
   (`youtube auth` opens the browser for consent).

Config is stored in `~/.config/tella-to-youtube/` (git-ignored, `chmod 600`).
Setup is a one-time thing; skip straight to the workflow once `doctor` is clean.

## Workflow

### Step 1: Grab from Tella

List recent videos and ask the user which one to publish.

```bash
python3 scripts/tella2yt.py tella list --limit 5
```

The API can return videos shared with the user as well as videos they created. Present the
recent candidates with their names and IDs, then require the user to explicitly confirm one.
Never infer the source video from list order or continue with an unconfirmed candidate.

After confirmation, inspect the selected video and read its full transcript — this is the
**primary input** for the title and description:

```bash
python3 scripts/tella2yt.py tella info <VIDEO_ID>
python3 scripts/tella2yt.py tella transcript <VIDEO_ID>
```

`tella info <VIDEO_ID>` also prints Tella's auto-generated **chapters**, which you
turn into YouTube timestamps in Step 2.

Now export and download the master (always 4K — the user wants 4K masters):

```bash
python3 scripts/tella2yt.py tella export <VIDEO_ID> --resolution 4k --download
# or, if a completed 4K export already exists:
python3 scripts/tella2yt.py tella download <VIDEO_ID>
```

Each recording gets its own folder: `~/Documents/tella-vids/<video-slug>/` (override the
base dir with `TELLA2YT_DOWNLOAD_DIR`). The composited master lands there as
`<slug>-master.mp4` — use it for the upload.

### Step 1b (optional): Split camera + screen tracks

If the user wants separate footage — e.g. the camera-only cut for vertical Shorts /
talking-head and the screen-only cut for everything else — run:

```bash
python3 scripts/tella2yt.py tella split <VIDEO_ID>
```

This downloads Tella's raw per-clip export and concatenates each source track by type
into the same video folder:

- `<slug>-camera.mp4` — camera (webcam) only, at its native resolution
- `<slug>-screen.mp4` — screen (display) only

Nothing is uploaded anywhere — the files just sit neatly in the video folder next to
the master. Requires `ffmpeg`. Only run this when the user asks for the separated
footage; it's not part of the default upload path.

### Step 1c (optional): Enhance the audio with Auphonic

If the user wants cleaner audio, run the master through an Auphonic preset before
uploading. This extracts the audio, processes it, and muxes it back with **no video
re-encode**:

```bash
python3 scripts/tella2yt.py audio enhance "[MASTER_MP4_PATH]"
# → writes <name>-master-enhanced.mp4 next to the input
```

Requires `ffmpeg`, `AUPHONIC_API_KEY`, and `AUPHONIC_PRESET` (the UUID of a preset the
user created in Auphonic — loudness, leveler, denoise, output format, etc.). The preset
is where all the audio settings live; the CLI just runs it. If `AUPHONIC_PRESET` isn't
set, tell the user to create one (Auphonic → Presets → New Preset) and see the README.
If enhanced, use the `-enhanced.mp4` file for the upload in Step 3.

### Step 2: Generate title + description

From the **full transcript** (plus Tella chapters and any angle the user gave),
generate a title and a description.

First ask **one** quick question with `AskUserQuestion` — keep it fast:

> **Got "[VIDEO_NAME]" ([DURATION]).** I've read the transcript. Any specific angle
> or keyword to target, or should I go with what the content suggests?

#### Title rules

1. **Length** 50–60 chars (max 70). Hard YouTube limit is 100.
2. **Primary keyword in the first 5 words.**
3. **Format** `[Keyword Hook] — [Engaging Qualifier]`.
4. **Power words** (1–2): "Actually", "Finally", numbers, timeframes, concrete results.
5. **Useful formulas**: `I [did X] in [timeframe] — here's how` · `[Tool/Method]:
   [Specific outcome]` · `How [audience] can [result] with [method]` · `Why [common
   approach] is wrong`.
6. **1–2 emojis** at start or end, matching tone.
7. **Avoid** ALL CAPS, clickbait, and starting with a brand name.

Present **3–4 title options** with character counts, ranked. Let the user pick one
(or supply their own).

#### Description rules

1. **Short.** 2–3 short paragraphs before the timestamps. No walls of text.
2. **Primary keyword in the first 25 words.**
3. **First 2 lines** are a compelling hook (what's visible before "Show more").
4. **Timestamps** starting at `0:00` — convert Tella chapters to `M:SS`.
5. **3–5 hashtags** at the end.
6. **No personal attribution** ("By ..."). Include relevant links if the user has them.

**Template:**

```
[1–2 sentence hook — primary keyword in first 25 words]

[1 short paragraph on what the viewer learns/sees]

[Optional links]

Timestamps:
0:00 — [Chapter title]
[M:SS — Chapter title]
...

#[Primary] #[Secondary] #[Topic]
```

#### Validate before upload

- Title < 100 chars (ideal 50–70).
- Description < 5,000 chars (aim < 2,000).
- Tags each < 500 chars; combined < 500 chars.

If anything exceeds a limit, truncate and warn the user.

Before writing the metadata file or uploading anything, show the user the final title,
description, tags, and privacy setting. Ask them to confirm both the metadata and one of
`public`, `unlisted`, or `private`. Do not infer privacy or continue without this confirmation.

### Step 2b (optional): Generate a thumbnail

If the user wants a thumbnail, generate **one** high-impact 16:9 image (no grid) with
OpenAI's gpt-image model:

```bash
python3 scripts/tella2yt.py thumbnail \
  --title "[CHOSEN_TITLE]" \
  --style "bold, high contrast, clean YouTube tech aesthetic" \
  --subject "[optional: person/subject to feature]" \
  --output "[VIDEO_FOLDER]/thumbnail.png" --crop-16x9
```

Requires `OPENAI_API_KEY`. The composition formula (emotion-first subject, room for a
3–5 word overlay, high contrast, rule of thirds) is adapted from the **SamurAIGPT
"youtube-thumbnail" skill** — credit it: https://github.com/SamurAIGPT/Generative-Media-Skills/blob/main/library/visual/youtube-thumbnail/SKILL.md
We call OpenAI's Images API directly with `gpt-image-2` instead of muapi.

Image models render text unreliably, so the prompt deliberately leaves text OUT — tell
the user to add the overlay in post (Canva/Photoshop). To attach the thumbnail to the
upload, pass `--thumbnail "[PATH]"` to the upload command in Step 3 (note: custom
thumbnails require a phone-verified YouTube channel; if the API rejects it, the user
adds it manually in Studio).

### Step 3: Upload to YouTube

Write the chosen title + description into a metadata JSON, then upload.

```bash
cat > /tmp/tella2yt-meta.json << 'META'
{
  "title": "[CHOSEN_TITLE]",
  "description": "[DESCRIPTION]",
  "tags": ["tag1", "tag2", "tag3"],
  "privacyStatus": "[CONFIRMED_PRIVACY_SETTING]",
  "categoryId": "28",
  "language": "en",
  "madeForKids": false,
  "embeddable": true
}
META

python3 scripts/tella2yt.py youtube upload "[VIDEO_FILE_PATH]" \
  --meta /tmp/tella2yt-meta.json \
  --meta-out /tmp/tella2yt-result.json
  # add --thumbnail "[VIDEO_FOLDER]/thumbnail.png" if you generated one in Step 2b
```

Use the `-enhanced.mp4` file as `[VIDEO_FILE_PATH]` if you ran Step 1c.
YouTube auto-generates captions — no need to upload an SRT. Use only the privacy setting
the user confirmed in Step 2.

The command prints the video ID, public URL, and Studio link. Surface all three to
the user.

## Error handling

- **`TELLA_API_KEY` not set** → run `tella2yt setup`, or export the key.
- **Transcript not ready** → Tella is still processing; wait and retry `tella transcript`.
- **Google libs missing** → `pip install --break-system-packages google-api-python-client google-auth google-auth-oauthlib`.
- **`client_secrets.json` not found** → run `tella2yt setup` (Step 3), or place the file in `~/.config/tella-to-youtube/`.
- **YouTube token expired / invalid** → `tella2yt youtube auth` re-runs consent.
- **Upload interrupted** → the uploader uses resumable uploads with 5 retries and exponential backoff; re-run if it exhausts them.
- **4K export is large** (1–4 GB) — that's expected; the resumable upload handles it.
- **Thumbnail: `OPENAI_API_KEY` not set** → run `tella2yt setup` (optional step) or export it.
- **Thumbnail rejected on upload (403)** → custom thumbnails need a phone-verified channel; add it manually in YouTube Studio.
- **Auphonic: no preset** → set `AUPHONIC_PRESET` to a preset UUID you created in Auphonic (see README).

## Notes

- **Category 28** = Science & Technology (a sensible default; change per content).
- **Core path is choose→generate→upload.** Two optional add-ons exist and only run when the user asks: a one-shot gpt-image thumbnail (Step 2b) and Auphonic audio enhancement (Step 1c). No A/B tests, no Drive archiving, no distribution — for the full pipeline see the separate `upload-to-my-youtube` skill.
- **Config** lives in `~/.config/tella-to-youtube/` and is git-ignored. Setup is one-time.
