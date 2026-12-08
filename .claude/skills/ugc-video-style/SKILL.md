---
name: ugc-video-style
description: House rules for making or editing short-form creator-style (UGC) videos, images, voice-overs and music so they look and sound real. Use whenever planning, generating (VidLab or any model), cutting, captioning or mixing a TikTok, Reel, Short, ad, presenter clip, travel montage, fashion clip, recipe clip or voice sample, even if the user does not mention style.
---

# UGC video style: apply on every make or edit

The evidence is `reference/ugc-style-library.md` (14 analysed reference
videos). Read it before planning a new video; this file is the checklist.

## 1. Pick the style first
Ask or infer which of the five styles the piece is, then follow its row:

| Style | Carried by | Length | Cut every | Audio target |
|---|---|---|---|---|
| Talking to camera | Voice | 30 s–4 min | 4–7 s jump cuts | Raw phone mic, -20 to -24 LUFS, pauses ≤1.5 s |
| Sponsored story ad | VO + captions + B-roll | 30–60 s | ~1.5 s | VO, -14 LUFS |
| Travel / lifestyle montage | Music + on-screen text | 9–40 s | ~1 s on the beat | Music, -14 LUFS, no gaps |
| Fashion pose clip | Music + backdrop | 4–5 s | 0–1 cuts | Music, -10 to -14 LUFS |
| Recipe / how-to | Hands + real sound | 20–45 s | ~1 s, slower at the end | Natural sound, about -22 LUFS |

Prefer styles that hide AI weak spots (montage, fashion, B-roll-led ads) when
the user has no preference: no lip sync, small or back-turned figures, short
shots.

## 2. Rules for every piece
- **Hook in 0–3 s**: big on-screen text, a confession line, "everyone does
  X, but have you heard of Y", a chat-bubble joke, or a striking first image.
- **9:16, phone look**: eye-level fixed phone, arm's-length selfie, POV, or
  drone/top-down. No cinematic framing.
- **Short shots**: from a 10 s generation, keep only the best 1–2 s for
  montages; 4–7 s for talking.
- **Busy hands**: every presenter shot has an action (product, brush, cup,
  phone) or a gesture.
- **Real rooms, believable light**: name the light source in every
  start-frame prompt (window daylight, warm downlights, golden hour, midday
  sun, fluorescent). Lived-in, not studio-perfect. One unplanned detail
  (someone passing, a pet, a glance off-camera) when it fits.
- **Products inside the lifestyle**: on a plane, in a café, in the hand
  mid-story; never a separate hard-sell block. Offer at the end.
- **Captions** for anything spoken: white, burned in, low-centre, a few words
  per line.

## 3. Audio realism (the biggest giveaway)
- **Never** put a clean studio voice over a phone-shot room.
- Write lines for speech: contractions, fragments, the odd "honestly" or
  "like". Keep each spoken line ≤10 s (about 25 words) per clip.
- Generate several takes (they cost cents) and pick the most natural.
- Best realism: a real recording (the user's or a consenting actor's) as the
  voice reference. Never clone a real creator's voice or likeness.
- Phone-mic-in-a-room chain for talking or VO audio (tested):
  ```bash
  ffmpeg -i in.mp3 -af "highpass=f=120,lowpass=f=8000,equalizer=f=2500:t=q:w=1.2:g=3,aecho=0.8:0.5:25|45:0.18|0.10,acompressor=threshold=-20dB:ratio=2:attack=10:release=150,loudnorm=I=-22:TP=-2:LRA=9" out.mp3
  ```
  For a produced ad VO, use `loudnorm=I=-14:TP=-1` and drop `aecho`.
- Music-led edits: one continuous bed, cuts on the beat, final mix about
  -14 LUFS.
- Check loudness after every mix:
  `ffmpeg -i out.mp4 -af ebur128=framelog=quiet -f null - 2>&1 | grep -A8 Summary`

## 4. VidLab notes (learned in use)
- VidLab 1.5 (`vidlab-video-flash`): $0.40 per 10 s clip, 9:16 or 16:9.
  Talking Video = `text` (≤ about 25 words) + start frame in `images`.
- MiniMax Speech 2.8: `extra.emotion: "calm"` is refused with
  `model_declined`; `"auto"`, `speed`, `<#0.5#>` pauses and `(breath)` /
  `(laughs)` work. HD is quoted at $0.15 but charges about $0.02 for a line.
- Seed Audio 1.5: describe the voice, room and mood in the prompt; about
  $0.045 for a 9 s line. Quotes show a $1.80 ceiling hold; only seconds made
  are charged.
- Always quote first and tell the user the price; follow any spending limit
  they set.
- **Consistent persona without the image model:** make one text-only clip
  with her face clearly visible, grab a frontal frame (`ffmpeg -ss 2.3 -i
  clip.mp4 -frames:v 1 ref.jpg`), upload it (`POST /v1/uploads`), then send
  it as `images` with `image_mode: "reference"`. Reference-mode clips open on
  the reference frame for about 1 s (skip it) and can carry its props over
  (keep those shots short).
- Downloads: VidLab's media host refuses Python's default client (403); use
  `curl -sSL`. Never re-run a paid job to re-download: list
  `GET /v1/generations` and fetch the outputs.
- `content_policy` blocks can hit harmless prompts (a hotel lobby walk-in);
  they're free. Reword once and retry.
- Explainer posts: AI footage never carries information. No readable text,
  labels, screens or dials in AI shots; every fact goes in overlay text and
  is checked against a source first.

## 5. Copying a creator's style
Copy the craft (format, framing, pace, light, hook structure, text style,
audio level). Never copy the person: no lookalike faces, voices, names,
handles, catchphrases, scripts or footage.

## 6. Keep the library growing
When the user sends a new reference video: contact sheet (ffmpeg, one frame
every ~5–9 s), cut count (`select='gt(scene,0.15)'`), loudness (`ebur128`),
pauses (`silencedetect=noise=-40dB:d=0.4`). Add an entry to
`reference/ugc-style-library.md`, update the tables if a new pattern shows
up, then commit and push.
