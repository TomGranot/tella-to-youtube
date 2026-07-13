# Agent instructions

This repository is a **universal agent skill**: grab a video from Tella, generate a title +
description from its transcript, and upload it to YouTube.

**Follow the workflow in [`skills/tella-to-youtube/SKILL.md`](./skills/tella-to-youtube/SKILL.md).**
It defines the grab step, the title + description rules, and the upload step.

All Tella and YouTube operations go through one CLI:
`skills/tella-to-youtube/scripts/tella2yt.py`. Run `python3 …/tella2yt.py doctor` to check that
setup is done, and `… setup` to configure it interactively.

Codex, Cursor, and similar agents: treat `SKILL.md` as your instruction set for any
"upload my Tella video to YouTube" request.
