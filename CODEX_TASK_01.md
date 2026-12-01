# Codex Task 01 — Build v1 of Misaki's Room

Read `DESIGN.md` first; it is the spec and the acceptance criteria live there.

## Your job
1. Scaffold the project (Vite + vanilla TS preferred) in this repository root.
2. Generate every image listed in DESIGN.md "Assets" using your built-in
   image generation (imagegen). Follow the Misaki canonical look exactly.
   Keep originals in `asset-originals/` and put web copies under the site's
   asset folder. If image generation fails for a technical reason, report the
   exact error in your final report and continue with the code using clearly
   named placeholder files — do NOT silently skip.
3. Implement all views, hotspots, panels, time-of-day system, outfit viewer,
   procedural WebAudio BGM toggle, and the 星屑キャッチ mini-game per spec.
4. Seed data files: `diary.json` (3 short cheerful entries in Japanese,
   dated 2026-11-29..2026-12-01, about Blender, music and starting SNS —
   generic, no real person's private info), `music.json` (4 songs),
   `lines.json` (at least 12 lines per time-of-day set is too much —
   do 6+ generic + 3 per time slot).
5. Build must pass: run `npm run build` until clean. Configure the build so
   the output lands in `docs/` and all asset URLs are relative.
6. Write/update `README.md` (run/build/deploy, structure, asset list).

## Rules
- Do NOT commit or push. Leave the working tree for review.
- Do NOT use absolute paths for assets.
- Add a visible boot-error overlay.
- Mobile-first: test layout mentally at 390px wide.
- Report at the end: files created, how each acceptance criterion is met,
  image generation results (success/failure per asset), and build output.
