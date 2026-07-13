---
name: tella-to-youtube
description: Grab the latest video from Tella, generate a title + description from its transcript, and upload it to YouTube in 4K. Pulls the recording + transcript automatically. No thumbnails, no A/B tests, no distribution — just grab, generate, upload. Use when the user says "upload video", "upload to youtube", "tella to youtube", or "/tella-to-youtube".
---

# Tella → YouTube

A minimal **grab → generate → upload** pipeline. It fetches your latest recording from Tella,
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

Fetch the latest video and its transcript.

```bash
python3 scripts/tella2yt.py tella latest          # newest video (name, id, duration, chapters)
python3 scripts/tella2yt.py tella list --limit 5  # if the user wants a different one
```

If the user names a specific video, use that ID; otherwise default to the latest.
Then read the full transcript — this is the **primary input** for the title and
description:

```bash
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

### Step 3: Upload to YouTube

Write the chosen title + description into a metadata JSON, then upload.

```bash
cat > /tmp/tella2yt-meta.json << 'META'
{
  "title": "[CHOSEN_TITLE]",
  "description": "[DESCRIPTION]",
  "tags": ["tag1", "tag2", "tag3"],
  "privacyStatus": "public",
  "categoryId": "28",
  "language": "en",
  "madeForKids": false,
  "embeddable": true
}
META

python3 scripts/tella2yt.py youtube upload "[VIDEO_FILE_PATH]" \
  --meta /tmp/tella2yt-meta.json \
  --meta-out /tmp/tella2yt-result.json
```

YouTube auto-generates captions — no need to upload an SRT. `privacyStatus` defaults
to `public`; use `unlisted` or `private` if the user wants a review step first.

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

## Notes

- **Category 28** = Science & Technology (a sensible default; change per content).
- **No thumbnails, no A/B tests, no audio enhancement, no Drive archiving, no distribution.** This skill is deliberately the minimal grab→generate→upload path. For the full pipeline, see the separate `upload-to-my-youtube` skill.
- **Config** lives in `~/.config/tella-to-youtube/` and is git-ignored. Setup is one-time.
