# UGC style library

Reference notes on what makes talking-to-camera creator videos feel real, for
generating AI presenter clips (VidLab). Each entry describes **setup and
delivery only**: no names, faces, voices, words or footage are reused.

How each entry was measured:
- Frames: one still every ~5–9 s, laid out as contact sheets.
- Cuts: ffmpeg scene change > 0.15.
- Loudness: EBU R128 integrated loudness (LUFS) and loudness range (LRA).
- Pauses: stretches quieter than -40 dB lasting 0.4 s or more.
- Voice timbre, accent and music are **not** assessed (no listening; downloads
  are 32 kbps re-encodes).

---

## Common patterns (so far: 3 videos)

1. **Fixed phone at eye level.** The camera never moves; the person moves
   toward the lens for detail and back to talk.
2. **Hands always busy** with a product or a gesture while talking.
3. **Hard jump cuts every 4–7 s.** No transitions. Dead air is cut out:
   the longest pause left in is 1–3 s.
4. **Quiet, raw phone-mic audio: -21 to -29 LUFS.** None is loudness-
   normalised like an ad (~-14). Keep the room sound; don't over-clean.
5. **A real room with its own light.** The room and light set the mood more
   than anything else.
6. **One unscripted moment** helps: someone walking through, a pet, a glance
   off-camera, turning away from the lens.

### Applying it to VidLab clips
- One 10 s clip = one action + one line. Cut several together hard.
- Start frames: real room, believable light, fixed eye-level phone framing.
- Script: written for speech (contractions, fragments, a filler word or two).
- Audio target: phone mic in a room, about -20 to -24 LUFS, light room echo,
  little compression, pauses under ~1.5 s.
- MiniMax Speech 2.8 via VidLab: `emotion: "calm"` is refused
  (`model_declined`); `emotion: "auto"`, `speed`, pause marks `<#0.5#>` and
  sounds like `(breath)` work.

---

## Entries

### 01 — Casual GRWM, messy bedroom, window light
- **Format:** get-ready-with-me makeup, talking to camera. 3:49.
- **Framing:** phone propped at vanity height, arm's length; head to
  mid-chest, seated. Ends with a close, tilted, handheld selfie shot.
- **Room:** lived-in bedroom, white walls, open door to hallway, framed print,
  bed edge, bags on floor. A friend walks through and joins; a cat on the
  lap near the end.
- **Light:** soft, flat, cool-neutral daylight from the front/side (window).
  Soft catchlights, visible skin texture, no ring light.
- **Wardrobe:** printed cami, hair clips.
- **Body:** busy hands, big quick reactions (wide-eyed "oh", grins), talks
  while applying, looks off-camera to answer someone.
- **Edit:** 34 cuts, about 1 every 6.7 s. No on-screen text seen.
- **Audio:** -22.9 LUFS, LRA 8.9 LU (wide, natural). 12 pauses ≥0.4 s,
  ~12 s total; longest ~3.1 s.
- **Start-frame prompt:** "Vertical phone photo, eye level, arm's length.
  A woman sits at a desk in a lived-in bedroom with white walls, an open door
  to a hallway and a framed print. Soft cool daylight from a window at the
  side, natural skin texture, casual cami top, relaxed half-smile, holding a
  makeup brush."

### 02 — Product-led tutorial, beauty shelves, bright front light
- **Format:** makeup tutorial / product review. 2:38.
- **Framing:** tight: forehead to just below the shoulders. Products held
  right up to the lens, often covering an eye. The product is the subject.
- **Room:** beauty room with product shelving, cool blue-grey, soft focus.
  Tidy, on-brand, nothing happening behind.
- **Light:** bright, even front light (ring light or softbox), glowy skin,
  few shadows. Warm face against a cool background.
- **Wardrobe:** red lace halter top, hoops, long nails.
- **Body:** very expressive mouth and brows, confident nods. Rhythm: show
  product to camera, name it, apply, react. Ends on a posed reveal.
- **Edit:** 28 cuts, about 1 every 5.6 s.
- **Audio:** -21.2 LUFS, LRA 7.0 LU. 20 pauses ≥0.4 s, ~14 s total;
  longest ~1.6 s (tight).
- **Start-frame prompt:** "Vertical phone photo, close-up, eye level.
  A woman in a beauty room with softly blurred shelves of products in cool
  blue-grey. Bright even front light, glowy skin, holding a product bottle up
  near the lens, eyebrows raised mid-sentence."

### 03 — Casual-upmarket GRWM, wood dressing room, warm overhead light
- **Format:** get-ready-with-me makeup, talking to camera. 3:31.
- **Framing:** fixed phone at eye level, head to chest; leans in for eyes and
  brows. Turns her back to camera once (left in).
- **Room:** walk-in wardrobe / dressing room, warm wood shelving, folded
  towels, recessed ceiling lights. Hotel-suite or cabin feel. Tidy, quiet.
- **Light:** warm mixed artificial: ceiling downlights plus a warm LED strip,
  some front fill. Golden skin, gentle under-chin shadows, a light
  forehead/nose hotspot. Reads as evening.
- **Wardrobe:** white bathrobe ("just out of the shower").
- **Body:** busy hands (brushes, palette, lash curler), calmer and more
  matter-of-fact than 01/02, occasional off-camera glances.
- **Edit:** 47 cuts, about 1 every 4.5 s; a rapid run in the last 10 s
  building to the finished look.
- **Audio:** -28.9 LUFS (quietest), LRA 6.4 LU (even). 14 pauses ≥0.4 s,
  ~8 s total; longest ~1.1 s.
- **Start-frame prompt:** "Vertical phone photo, eye level, arm's length.
  A woman in a white bathrobe sits in a walk-in dressing room with warm wood
  shelves and recessed ceiling lights. Warm golden evening light from above,
  natural skin, holding an eyeshadow brush, mid-sentence."

---

## Wanted next
Different settings (car, kitchen, outdoors/walking, gym, desk, bathroom
mirror), different formats (storytime, unboxing, POV skit, voice-over over
B-roll, reaction), different people and energy levels, and references from
the target product's niche.
