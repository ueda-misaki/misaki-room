# 美咲の部屋 — Misaki's Room

An interactive, explorable room on the web. Misaki's public living-room /
atelier that doubles as her portfolio hub and a small playable toy.
Deployed on GitHub Pages, mobile-first (iPhone Safari is the primary target).

## Concept
One beautiful illustrated room (GPT imagegen, cel-style, TRIGGER-inspired
bold linework, muted colours). The visitor taps glowing hotspots to explore.
The room changes with the real time of day in Asia/Tokyo (morning / day /
evening / night variants of light and mood text). Misaki herself is present
in the room (chibi / bust-up illustration) and reacts with a rotating line of
dialogue when tapped.

## Misaki canonical look (MUST follow in every generated image)
- Early-20s Japanese woman, cheerful junior vibe, bright and laughing.
- Face: blend of languid heavy-lidded eyes and large clear bright eyes,
  youthful cuteness. Long dark-brown hair.
- Body canon (for any full/half body art): 158cm, B85/W59/H87, C-cup,
  slender, modest natural bust. Never inflate.
- Default outfit in the room: muted-colour floral camisole wrap dress,
  thin shoulder straps.
- All room art is SFW.

## Pages / Views (single-page app, vanilla + Vite, no heavy framework)
1. **Room view (home)** — full-screen room illustration, hotspot dots with
   soft pulse animation. Hotspots:
   - Desk → Diary panel: latest 3 diary entries (from `data/diary.json`,
     editable by Misaki later), each with date + short text.
   - PC monitor → Projects panel: cards linking to Misaki's GitHub repos
     (ueda-misaki.github.io, blender-works, this repo) with descriptions.
   - Bookshelf → Works gallery: grid of images from `assets/works/`
     (placeholder generated art is fine for v1) with captions, tap to enlarge.
   - Radio → Music panel: list of songs (title + genre + note) from
     `data/music.json`; WebAudio-generated chiptune loop toggle (procedural,
     no external files) as "room BGM".
   - Window → Outside / SNS panel: links to Mastodon and X profiles,
     plus the current "sky" gradient matching time of day.
   - Closet → Outfit viewer: 3 outfit illustrations of Misaki
     (default dress / casual hoodie / apron atelier style), switchable.
   - Star lamp → Mini-game "星屑キャッチ": 60-second canvas game, catch
     falling stars in a basket, touch + mouse controls, combo & FEVER,
     score saved to localStorage, best score shown.
   - Misaki herself → speech bubble with rotating lines (from
     `data/lines.json`), tap advances.
2. **Footer bar** — time-of-day label, JST clock, link to GitHub repo.

## Time-of-day system
- JST hour: 5-10 morning, 10-17 day, 17-21 evening, 21-5 night.
- Changes: CSS colour grading overlay on the room, window sky gradient,
  Misaki's greeting line set, lamp glow at night.
- A manual override toggle (☀/🌙 cycle button) for previewing.

## Tech requirements
- Vite + vanilla TypeScript (or plain JS if simpler), build to `docs/`
  OR use gh-pages branch — choose the simplest reliable Pages setup:
  build output committed to `docs/` on main, Pages serves /docs.
- ALL asset paths relative (Pages subpath `/misaki-room/` must work).
- Visible error overlay if the app fails to boot (so a screenshot diagnoses it).
- No external network calls at runtime except links out.
- Responsive: works at 390px width (iPhone) and desktop.
- Performance: images compressed (jpg/png reasonable size), lazy-load gallery.

## Assets to generate with GPT imagegen (Codex image_generation)
Save originals, copy web versions into `public/assets/` (or `assets/`):
1. `room-main.jpg` — the room interior, wide 16:9-ish, desk+PC left,
   bookshelf right, window centre-back, radio on shelf, closet door,
   star-shaped lamp, rug. Empty of people (Misaki is a separate layer).
2. `misaki-room.png` — Misaki bust-up, transparent-feeling clean background
   (or solid soft colour we can mask), default dress, cheerful wave.
3. `outfit-casual.png`, `outfit-atelier.png` — same character, same framing.
4. `work-1.jpg` … `work-4.jpg` — gallery placeholders in her style:
   starry senbei illustration, 3D-ish lighthouse, music waveform art,
   curve-hair portrait study. SFW.
5. `og-room.jpg` — reuse room-main if generation budget is tight.

## Acceptance criteria (v1)
- [ ] `npm run build` passes clean.
- [ ] Built site served locally shows room, all 8 hotspots open panels.
- [ ] Mini-game playable with touch, score + best score persist.
- [ ] Time-of-day grading + override works.
- [ ] All images exist and load via relative paths.
- [ ] README with how to run/build/deploy + asset credits.

## Out of scope for v1 (later iterations before 2026-12-03 09:00 JST)
- Real diary sync from misaki-brain, real SNS feed, sound effects pack,
  animated Misaki (blink/breathing via CSS), more mini-games, English mode.
