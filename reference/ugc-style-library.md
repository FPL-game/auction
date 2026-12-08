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

## The five styles (16 reels, 14 unique)

| Style | Entries | Carried by | Length | Cut every | Audio | Ease with AI |
|---|---|---|---|---|---|---|
| Talking to camera | 01–03 | Voice | 2–4 min | 4–7 s | Raw phone mic, -21 to -29 LUFS, pauses ≤1–3 s | Hardest |
| Sponsored story ad | 04 | Voice-over + captions + B-roll | ~60 s | ~1.5 s | VO, -14 LUFS | Medium |
| Travel / lifestyle montage | Account A, 08, 09 | Music + on-screen text | 9–40 s | 1–1.5 s, on the beat | Music, -14 LUFS, no gaps | Easy |
| Fashion pose clip | 05, 06 | Music + strong backdrop | 4–5 s | 0–1 cuts | Music, -8 to -17 LUFS | Easiest |
| Recipe / how-to | 07 | Hands + real sound | ~40 s | ~1 s, then slower | Natural sound, -23 LUFS, wide range | Medium (hands) |

## Rules that held across all 14
1. **Hook in the first 2–3 s**: big on-screen text, a confession, a
   "everyone does X, but have you heard of Y", a chat-bubble joke, or a
   striking first image.
2. **Vertical 9:16, phone look.** No cinematic letterboxing or slow
   establishing shots.
3. **Short shots.** Montages cut every ~1 s on the beat; even talking videos
   cut every 4–7 s. Nothing sits still without a reason.
4. **Hands and bodies are always doing something.**
5. **Real places with their own light**: window daylight, warm downlights,
   tropical sun, station fluorescents. The light sets the mood.
6. **Audio matches the style**: raw and quiet for talking and cooking,
   normalised and continuous for music-led edits. Never a polished studio
   voice over a phone-shot room.
7. **Products sit inside the lifestyle** (app on a plane, laptop in a café),
   not in a separate pitch segment.

## Common patterns for talking to camera (01–03)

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

## Account A — outdoor adventure travel reels (5 reels, Instagram)

A completely different style from 01–03: **music-driven montages with no
talking to camera.** The words are on-screen text, not speech.

### What repeats across the account
- **Format:** short beat-cut montages of dramatic nature spots. 9–39 s
  (most 9–23 s).
- **Hook as on-screen text, first 2–3 s.** Two recurring structures:
  - "Everyone talks about / wants to [famous place]. But have you heard
    of…", then a cut to the lesser-known place with its **name as a small
    label** (white box, black text).
  - Chat-message meme: "Friend: wanna go hang out at the river?" /
    "Me: That sounds so relaxing!", then a cut that reveals the extreme
    reality (abseiling down a waterfall).
  - Variant: a reflective quote in **thin handwritten script**, one line per
    shot, over a montage.
- **The person is small in the frame, or seen from behind.** Back to camera
  looking at the view, sitting on a cliff edge, arms raised under a
  waterfall, a tiny figure in a huge landscape, swimming from above. Faces
  appear only briefly (a smile at camera, a selfie).
- **Shot types:** POV (legs dangling over a drop), drone or top-down, wide
  establishing shot, underwater, rope swing, group moments (friends in a
  hot spring, a birthday in a van).
- **Edit:** cuts land on a beat, about every 1.1–1.6 s (8 cuts in 13 s,
  20 in 23 s, 22 in 39 s). One reel is a single 9 s shot with chat bubbles
  popping in.
- **Light and colour:** bright midday sun or golden hour, saturated
  turquoise water, green, orange rock. Polished, high-contrast travel grade.
- **Wardrobe:** bright activewear (lilac, pink, red, yellow), helmets and
  harnesses for adventure shots, beanies and puffers for cold tops.
- **Audio:** **-14 LUFS, normalised, LRA 1.4–5.5 LU, no pauses at all.**
  A continuous music bed (assumed from the numbers; not listened to). This is
  the opposite of 01–03's quiet phone-mic speech.
- **One sponsored reel (39 s)** blends the same adventure shots with
  everyday ones (café table, laptop, phone screen showing a planning app),
  so the product sits inside the lifestyle.
- **Delivery:** 1080×1920 or 720×1280, 30 fps, high bitrate (sharp footage).

### Why this suits AI video
- No lip sync and no spoken voice: the two biggest giveaways are gone.
- Small or back-turned figures hide face and hand artefacts.
- Landscapes, water and light are where video models are strongest.
- 1–1.5 s shots hide any drift that builds up across a 10 s generation.

### Recipe
1. Hook: 2–3 s on-screen text over the first shot (own wording, using one
   of the structures above).
2. 8–15 shots of 1–1.5 s, each made from one start frame (VidLab 1.5, use
   the first 1–2 s of each 10 s clip). Mix: from behind looking at a view,
   POV, top-down, wide with a tiny figure, one close smile.
3. A small place-name label on the reveal shot.
4. Music bed (Suno V6 via VidLab, or licensed music), cut on the beat,
   final mix about -14 LUFS.
5. For a product: 2–3 everyday shots (phone, laptop, café) between the
   adventure shots.

**Start-frame prompts:**
- "Vertical photo, a woman in a lilac sports top sits on the edge of a high
  sandstone cliff, back to camera, looking over a deep green canyon with a
  waterfall. Bright midday sun, saturated colours, travel photography."
- "Vertical photo, POV looking down at your own hiking shoes dangling over
  a rocky ledge above a canyon, a woman sitting further along the rock.
  Bright natural light."
- "Vertical drone photo looking straight down at a swimmer floating in a
  clear turquoise river pool surrounded by rocks and yellow leaves."
- "Vertical photo, a tiny figure stands in a curved red-rock slot canyon
  beside an emerald pool, golden reflected light."

---

### 04 — Sponsored app ad: voice-over + lifestyle B-roll + captions
- **Format:** paid partnership for a language-learning app, 59 s. A
  confession hook ("I'm kind of embarrassed to admit… and yet I still
  don't…"), then the product as the fix, then a discount call to action.
- **Structure:** talking to camera in a few outfits and rooms, cut with
  B-roll that follows a trip story: packing a suitcase, walking down an
  airport jet bridge, using the app on a plane, sitting on a beach at
  sunset, close-ups of the app on a phone held over a chunky knit blanket.
- **Signature prop:** she holds a **small wireless clip mic up to her
  mouth** in the talking shots. It signals "real creator talking to you"
  and doubles as the audio source.
- **Text:** white burned-in captions, low-centre, a few words per line,
  for the whole video. A big hand-drawn-style word ("LEARN") at the end.
  Large white text over the opening hook.
- **Edit:** 34 cuts, about 1 every 1.5 s once it gets going (first 8 s are
  one shot for the hook).
- **Light:** soft daylight interiors (white rooms, sheer curtains, pampas
  grass), plus golden-hour travel shots.
- **Wardrobe:** cosy and bright: pink fleece, red cardigan, yellow knit.
- **Audio:** -14.3 LUFS, LRA 3.7 LU, no pauses. Voice-over runs
  continuously (likely with a quiet music bed; not listened to).

### 05 — Fashion pose clip: night balcony, landmark behind
- **Format:** 5 s single shot, no cuts, no text. Music only.
- **Shot:** full body, camera at waist height, framed by open French
  windows and curtains. A lit landmark tower fills the background at night.
- **Body:** playful posing to the beat: arms up, a kick-back leg pose,
  holding a glass of champagne, a hand on the window frame.
- **Light:** warm room light on her, the bright gold landmark behind; dark
  sky. No visible lighting kit.
- **Wardrobe:** black strapless mini dress, hot-pink platform heels.
- **Audio:** -16.9 LUFS, LRA 2.0 LU, continuous.

### 06 — Fashion pose clip: metro platform, train passing
- **Format:** 4 s, music only, no text. One shot then 4 fast cuts in the
  last 2 s (about every 0.35 s).
- **Shot:** full body, camera at hip height, standing in front of platform
  screen doors while a train blurs past behind.
- **Body:** casual poses to the beat: hands in pockets, a knee-up "flamingo"
  pose, a look back over the shoulder, a spin.
- **Light:** flat, cool fluorescent station light; the motion blur of the
  train adds energy.
- **Wardrobe:** pink knit off-the-shoulder top and matching shorts, pink
  shoulder bag, slippers with white socks.
- **Audio:** **-7.6 LUFS** (very loud, typical of a trending sound), LRA
  1.3 LU.

### What 04–06 add
- **Sponsored ads use story + B-roll + captions**, not a long monologue.
  Talking shots are short; the visible clip mic sells authenticity. Hook in
  the first 2–3 s, product mid-way, offer at the end.
- **Fashion clips are 4–5 s**, one location with a strong backdrop (a
  landmark at night, a moving train), full body, playful poses on the beat,
  music only. Short and easy to generate: one VidLab clip covers it.
- Music-led clips sit at -7 to -17 LUFS; spoken ones at -14 when produced,
  -21 to -29 when raw.

**Start-frame prompts:**
- "Vertical photo, a woman kneels on a bedroom floor packing a suitcase,
  holding a small black clip-on microphone near her mouth, smiling at the
  camera. Soft daylight, white wardrobe behind."
- "Vertical full-body photo at night, a woman in a black mini dress and pink
  platform heels poses in open French windows with a lit tower behind her,
  holding a glass of champagne, warm room light."
- "Vertical full-body photo, a woman in a matching pink knit set stands on
  a metro platform in front of screen doors, a train blurring past behind
  her, cool fluorescent light."

---

### 07 — Recipe clip: home kitchen, hands and bowl, real kitchen sound
- **Format:** quick recipe (salmon rice bowl), 37 s, no talking to camera.
- **Framing:** fixed phone at counter height, square-on. The face is often
  cropped out (torso and hands only). Cuts to overhead close-ups of hands
  (flaking fish, pressing rice, pouring sauce from a bottle).
- **Room:** clean modern kitchen, white counter, wood cabinets, steel
  appliances. Daylight plus kitchen lights, neutral.
- **Wardrobe:** plain cream sweatshirt, hair tied back.
- **Ending:** eats a bite with chopsticks and does a chef's-kiss reaction.
- **Edit:** 28 cuts, about 1 every 0.8–1 s in the first 15 s, slowing to
  2 s for the eating at the end.
- **Audio:** -22.7 LUFS with a **huge LRA of 24.8 LU** and 16 pauses
  (longest 2.5 s). Real kitchen sounds (scraping, pouring, crunching) with
  quiet gaps: an ASMR-style mix, not a music bed. (Inferred from the
  numbers; not listened to.)

### 08 — Luxury resort montage: Maldives, POV and details
- **Format:** 17 s, music only, no text.
- **Shots:** follow-cam walking down a jetty, a speedboat ride with an arm
  out, a beach cabana with cushions, a staff member pouring wine, a picnic
  box opened by hand, a hand holding a coconut, palm trees, a white beach,
  turquoise water with overwater villas.
- **Edit:** a cut almost exactly every 1.0 s, metronomic, on the beat.
- **Light:** hard midday tropical sun, deep blue sky, saturated turquoise.
- **Wardrobe:** cream slip dress, straw sun hat, sunglasses.
- **Audio:** -14.1 LUFS, **LRA 0.4 LU** (a flat, compressed music track).
- Low resolution (360×640) in this download.

### 09 — City travel vlog: Turkey, sponsored, text hook in Russian
- **Format:** 40 s travel montage with a brand partner name in the opening
  text (Russian: "Exploring Turkey with [brand]").
- **Hook:** a mirror selfie in a hotel room with a bold two-line title
  (white caps plus a yellow script word) and the brand name.
- **Shots:** sweet-shop display close-up, old stone shop with flowers and a
  flag, an ice-cream vendor, a yacht in the harbour, ancient columns, her
  at ruins (selfie arm out, side profile with sunglasses), at a seaside
  viewpoint, a seafood lunch with a glass of wine, a castle wall at dusk,
  a lit archway at night.
- **Arc:** morning hotel → day sights → lunch → dusk → night.
- **Edit:** 40 cuts, almost exactly every 1.0 s on the beat after the hook.
- **Light:** bright blue-sky daylight with strong colour, ending in warm
  night lighting.
- **Audio:** -14.1 LUFS, LRA 3.5 LU, continuous music.

---

## Wanted next
Still missing: car, gym, desk, bathroom mirror, walking-and-talking
outdoors; storytime, unboxing, POV skit, reaction; male creators; and
references from the target product's niche.
