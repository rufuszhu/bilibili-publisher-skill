---
name: bilibili-publisher
description: Use when uploading or updating Bilibili videos, creator-center drafts, covers, tags, descriptions, BVID metadata, or biliup-based publishing from local video assets.
---

# Bilibili Publisher

Use this skill to publish local video packages to Bilibili with `biliup`, then verify the submitted archive from the creator account.

Keep account-specific defaults outside this public skill. If the user has a private instruction file, read it before publishing and let it override defaults for title, description, tags, category `tid`, visibility, and credential paths.

## Required Inputs

- Local video file, usually `.mp4`.
- Cover image.
- Title, description, dynamic text, tags, and category `tid`.
- A local `biliup` installation.
- Bilibili login state, usually `cookies.json`, stored outside any repository.

Never print or commit cookies, `SESSDATA`, `bili_jct`, access tokens, QR-code login artifacts, or full credential JSON.

## One-Time Setup

Install `biliup` in an isolated environment outside the project:

```bash
python3 -m venv ~/.config/<publisher-name>/bilibili/.venv
~/.config/<publisher-name>/bilibili/.venv/bin/python -m pip install biliup
```

Log in from a directory that is outside the repository:

```bash
cd ~/.config/<publisher-name>/bilibili
~/.config/<publisher-name>/bilibili/.venv/bin/biliup login
```

If the login command needs a real terminal and the agent shell reports `not a terminal`, ask the user to run the command manually or use a pseudo-terminal approach. Prefer QR login over password login.

Verify login with a read-only command:

```bash
~/.config/<publisher-name>/bilibili/.venv/bin/biliup list --max-pages 1
```

## Publishing Workflow

1. Inspect local assets.
   - Confirm the video and cover exist.
   - Use `ffprobe` or equivalent to confirm duration, streams, resolution, and file size.
   - Confirm the video is within Bilibili limits for file size, duration, codec, and resolution.

2. Build metadata.
   - Use the user's explicit title rule or title source.
   - Choose the most relevant Bilibili category `tid`.
   - Use concise tags separated by commas.
   - Include truthful AI/media disclosure if the content uses AI-generated or AI-assisted assets.
   - Set `--copyright 1` for original videos unless the user says it is reposted.
   - Set `--no-reprint 1` when the user wants reposting disabled.
   - For first automation runs, prefer `--is-only-self 1` so the user can inspect before public release.

3. Upload with `biliup upload`.
   - Run from the directory containing the saved login cookie, or pass `--user-cookie`.
   - Include explicit `--submit`, `--tid`, `--cover`, `--title`, `--desc`, `--dynamic`, and `--tag`.
   - Use `--submit web` by default unless a private instruction says another submit interface is required.

4. Verify after upload.
   - Read the upload command output for `aid`, `bvid`, and success message.
   - Run `biliup show <BVID>` to verify title, description, cover, tags, `tid`, visibility, and state.
   - Run `biliup list --is-pubing --max-pages 1` when the archive is still processing or reviewing.

5. Save a local upload result file next to the video package when appropriate.
   - Include `bvid`, `aid`, URL, visibility, title, category, `tid`, tags, video path, cover path, and current state.
   - Do not save secrets.

## Command Pattern

```bash
~/.config/<publisher-name>/bilibili/.venv/bin/biliup upload \
  --submit web \
  --copyright 1 \
  --tid <tid> \
  --cover "<cover-path>" \
  --title "<title>" \
  --desc "<description>" \
  --dynamic "<dynamic-text>" \
  --tag "<tag1,tag2,tag3>" \
  --no-reprint 1 \
  --is-only-self 1 \
  "<video-path>"
```

Remove `--is-only-self 1` only after the user explicitly approves public publishing.

## Common Mistakes

- Treating Bilibili cookies as harmless config. They are account credentials.
- Uploading from a repo directory and accidentally writing `cookies.json` or QR artifacts into version control.
- Using the default `tid` without checking the content category.
- Publishing publicly on the first automation run.
- Assuming upload success means review or transcoding is complete. Verify with `show` or `list`.
- Forgetting `--no-reprint 1` when the user wants original work protected.

## Verification Checklist

Before reporting success, provide evidence for:

- BVID and URL.
- Archive state, such as reviewing, processing, passed, rejected, or self-only.
- Title, category `tid`, tags, description, and cover URL.
- Visibility setting.
- Any review, transcode, or rejection messages.
