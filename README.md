# Bilibili Publisher Skill

Agent skill for publishing local video packages to Bilibili with `biliup`.

## What It Covers

- Installing and using `biliup` from an isolated local environment.
- Logging in with QR/cookie-based Bilibili creator credentials.
- Uploading videos with cover, title, description, dynamic text, tags, and category `tid`.
- Submitting as self-only for first-run verification.
- Verifying BVID, archive state, cover, metadata, and review status after upload.

## Files

- `SKILL.md` - the reusable agent skill.

## Notes

Keep cookies, `SESSDATA`, `bili_jct`, account IDs, BVIDs, and account-specific defaults outside this public skill.
