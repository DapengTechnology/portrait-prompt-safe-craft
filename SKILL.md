---
name: portrait-prompt-safe-craft
description: Standalone compliant prompt writer for Douyin aesthetic girl portraits (T2I / 4-view sheets) and Muse Video 2 short videos (Reference-Image / I2V and Text-to-Video / T2V, plus Seedance, Sora, Veo, Kling, Runway). Centered on crystal-clear transparency, clean everyday realism, and nuanced affectionate micro-expressions (通透、真实、表情细腻), combining false-positive-safe phrasing, strict reference delegation, self-contained T2V, exposure lock, iPhone native clarity, subtle human camera rhythm, multi-view anti-bleed tags, dual audio (diegetic room sound or Live Sound dialogue), and a verified 10s selfie gold-standard template. Use for Douyin aesthetic portraits, 4-view sheets, Muse dual-version prompts, fixing blocked prompts, pure/tender daily sweet-girl videos, or choreography replication (抖音氛围感生图、四视图角色表、Muse短视频提示词、通透真实表情细腻、参考图版、文生视频版、双版本、防误杀、裁图过审、曝光对齐、苹果原相机通透质感、Live Sound对白、10秒自拍黄金母版).
---
# Portrait Prompt Safe Craft

Standalone prompt-crafting skill for **compliant Douyin aesthetic portrait images**, **4-view character reference sheets**, and **Muse Video 2 short-video generation (Reference-Image / I2V and Text-to-Video / T2V)**. Built specifically for Douyin sweet/pure everyday female aesthetics—balancing **crystal-clear optical transparency (通透)**, **clean authentic realism (真实)**, and **nuanced emotional micro-expressions (表情细腻)** while preventing automated safety-filter false positives. Strictly for benign, non-explicit everyday portrait and lifestyle content.

## Core Aesthetic North Star (通透 · 真实 · 表情细腻)

1. **Crystal-Clear Transparency (通透)**:
   - Default to **clean, glass-like iPhone native front-camera clarity**: `natural optical focus without heavy background blur`, `authentic iOS clarity and micro-contrast`, `crisp transparent indoor air`, `bright luminous skin tone`, `clear sparkling eye catchlights`, and `zero haze, zero frosted grain, zero darkening or exposure drop, zero artificial beauty glow`.
   - Avoid `raw / unedited / low-key / heavy sensor grain` in bright Douyin clips—they trigger grey lifted blacks and a frosted/hazy look. Reserve `35mm film grain / low-key` strictly when the user explicitly requests retro or moody night cinema style.
2. **Clean Everyday Realism (真实，但不邋遢)**:
   - Keep natural, pure, pretty everyday realism: `fine visible pores`, `faint cheek flush`, `delicate loose wisps of hair catching the light`, `natural unpainted lips`, and authentic lived-in settings (`Leave the background alive.`).
   - **Take only the technical best from documentary UGC**: keep subtle handheld wrist sway/walking bob, `framing lags a fraction behind her movement`, one brief natural focus adjustment, concrete ambient room sounds, and natural mid-motion cutoffs (`recording stops mid-step`). **Do NOT** import scruffy/worn ad clichés (`pilling sweater`, `smudged yesterday's mascara`, `chipped nail polish`, `nose redness`, `ordinary subway-stranger`) and **never** ban direct eye contact—first-person eye contact is the soul of Douyin mood videos.
3. **Nuanced, Delicate Micro-Expressions (表情细腻)**:
   - Build quiet emotional arcs rather than forced idol acting (skip exaggerated waving, cheek-puffing, peace signs, or jumping unless replicating a dance/cheer video).
   - Focus on subtle transitions: glancing briefly at steps or an everyday object, lifting clear tender eyes straight into the lens, lingering affectionate gaze, slow natural blinks, slight shy head tilt, tucking a loose hair strand behind the ear, gentle closed-lip smile softening into a bashful half-smile, or a quick half-second innocent side tongue-tip peek followed by an amused half-smile.

## Core Technical Rules

1. **False-positive-safe editorial phrasing**: Strictly non-explicit. Replace classifier triggers with clean everyday fashion, gesture, and cinematography terms (see Keyword Audit below).
2. **Dual-mode support (Reference-Image vs. Text-to-Video)**:
   - **Version A — Reference-Image Mode (I2V / Subject-Scene Ref)**: Strip out *all* redundant garment, hair, and background color descriptions. Delegate identity, hair, outfit, props, and setting completely to the photo (`featuring the exact same person, face, hairstyle, outfit, and background setting from the reference image`) and lock exposure to match the reference photo's full brightness.
   - **Version B — Text-to-Video Mode (T2V)**: Omit every phrase referencing an uploaded image (`from the reference image`, `matching the reference photo`). Explicitly describe natural pure everyday features, clean luminous skin with fine pores, neutral everyday OOTD clothing, lived-in bright setting, and self-contained lighting.
   - **Delivery default**: Output Version A when the user attaches a photo, Version B when given only text, and **both separate copy-ready code blocks** when asked for dual versions (参考图 + 文生视频 / 双版本).
3. **Multi-image binding & character-sheet anti-bleed**:
   - When referencing a 3-view or 4-view character sheet, always add: `(ignore the grey studio backdrop and the several views, it is only her reference)`.
   - Bind small props/accessories that must stay faithful with dedicated close-ups (`Keep the [item] exactly as in @ImageN`).
4. **Flexible reference mode (Subject/Scene Consistency vs. First-Frame Alignment)**:
   - **Subject/Scene Reference (Default)**: Keep identity, outfit, and setting consistent without locking frame 0 so eye-level framing and natural motion start freely.
   - **First-Frame Alignment (Strict I2V)**: Only when frame 0 is locked. Avoid sharp pose/shot-size jumps inside 3s clips; generate a continuous 10s+ take and trim in post, or crop frame 0 to match.
5. **Pure-positive single-box structure & zero "Pink Elephant" verbs**: Omit `Negative Prompt:` unless requested for a dual-box UI. Never write forbidden motion verbs (`turning around`, `reversing direction`, `U-turn`, `stepping back`, `morphing scenery`).
6. **Single-instance lock**: Always include `Only ONE main subject is present in the foreground`.

## High-False-Positive Keyword Audit

Replace common automated-classifier triggers with neutral equivalents before finalizing:

- `bare skin` -> `clean, realistic unretouched skin texture with fine visible pores`
- `intimate moment / close-mic breathy` -> `quiet everyday moment` / `clear natural speaking voice`
- `sexy / seductive / teasing / flirty / revealing` -> `tender, warm, affectionate` or `bright, playful, shy`
- `plump / curves / cleavage / chest-up` -> omit body-shape descriptors; use `eye-level arm's-length selfie framing` or `upper-body framing`
- `half-lidded / smirk` -> `clear, tender gaze` / `easy, bashful half-smile`
- `licking / wet / sensual` (for side tongue-out / 侧吐舌头) -> `lightly peeking the tip of her tongue to one corner of her mouth for half a second—then immediately pulls it back with an easy, amused half-smile`
- Stacked I2V garment/pose terms (`mini dress`, `strapless`, `sheer stockings`, `crouched`) -> delegate completely in Version A (`wearing the exact outfit and styling from the reference image`); use neutral everyday wording only in Version B (T2V)

## Mode 1: Portrait Photos & 4-View Character Sheets (T2I)

- **Candid Portrait (9:16 or 4:3)**: One concise copy-ready English paragraph (80–150 words) covering camera angle/framing, clean luminous natural skin with fine pores and loose hair wisps, tender everyday expression, neutral OOTD layering, bright lived-in setting with crisp transparent air, and `clean image with no text or UI overlays`.
- **4-View Character Reference Sheet (16:9, for Muse/Soul 2.0)**: Seamless mid-grey studio backdrop, 4 views side by side — LEFT: head-and-shoulders close-up facing camera; followed by 3 equal-scale full-length views (front, right profile, back) wearing the exact video outfit. Keep clean natural skin texture (fine pores, soft natural blush, subtle asymmetry) without airbrushed plastic gloss; disable prompt enhancer.

## Mode 2: Muse Video 2 Short-Video Prompts (Pure-Positive Single-Box)

Honor explicit user durations (`3s`, `10s`, `11s`, `14s`, `15s`); default `10 seconds`. Output one copy-ready English prompt in a code block followed by a concise 1–3 line Chinese director's note.

Build in 4 streamlined blocks:

1. **Premise, Location & Identity Binding**:
   - Open with candid real-life immediacy (`An unguarded [N] seconds of real life. Candid vertical 9:16 iPhone native front-camera selfie footage...`), concrete place, `Only ONE main subject is present in the foreground`, clean natural skin/eye anchor, and duration.
   - Apply Version A (strict reference delegation) or Version B (self-contained T2V).
2. **Beat-by-Beat Emotional Timeline**:
   - Divide into timed beats (`0–3s`, `3–7s`, `7–10s`, or tight beat-synced choreography timestamps starting at `0.0s` for dance/gesture replication).
   - Keep a single cohesive action chain with delicate eye transitions, soft blinks, subtle head tilts, natural hand touches (adjusting a hair wisp or prop), and organic mid-motion cutoffs (`Framing lags a fraction behind her movement as recording stops mid-step.`).
3. **Camera, Operator Flaws & Exposure**:
   - Specify `Handheld ~26mm iPhone native front-camera lens`, `natural optical focus without heavy background blur`, `authentic iOS clarity and micro-contrast`, `subtle walking bob` / `wrist sway`, one brief natural focus adjustment, `Bright, clean, even overhead lighting matching the exact exposure, highlights, and brightness of the reference photo from start to finish; crisp transparent air, zero haze, zero darkening or exposure drop, zero artificial beauty glow`.
4. **Audio (Choose One Mode)**:
   - **Mode A — Silent / Diegetic Room Sound (Default for Douyin BGM dubbing)**: `Completely silent protagonist; zero dialogue, zero speaking, zero narration, zero voice-over, zero singing, zero whispered words, zero music.` Plus 3–5 concrete room sounds.
   - **Mode B — Live Sound Natural Dialogue (When audible speech is requested)**: Start with `Live sound:` + 3–4 room sounds + `Intelligible [target language] dialogue, natural everyday speaking voice, accurate lip sync, no soundtrack or narration. The quoted lines happen once each, in order, casually, as if just thought of. Keep natural breaths and pauses.` Keep spoken quotes in one clean target language without parenthetical translations or breathy/ASMR triggers.

## Verified Gold-Standard Template (10s Everyday Selfie Reference)

Use this tested, high-success structure as the baseline blueprint for candid daily Douyin girl reference-image videos (swap only the location, natural prop/action, and diegetic room sounds while keeping the pacing, delegation, and optical clarity DNA intact):

```text
An unguarded 10 seconds of real life. Candid vertical 9:16 iPhone native front-camera selfie footage recorded in a bright, ordinary residential stairwell. Only ONE main subject is present in the foreground, featuring the exact same person, face, hairstyle, outfit, and background setting from the reference image. Clean, realistic unretouched skin texture with fine visible pores, faint cheek flush, and natural unpainted lips. Duration: 10 seconds.

0–3s: Walking slowly down the bright tiled steps in an eye-level arm's-length selfie framing, she glances briefly down to watch her footing, then looks back up into the lens with a calm, gentle expression and a soft closed-lip smile.

3–7s: As her arm moves naturally with her unhurried footsteps along the railing, she uses her free hand to casually adjust a loose strand of hair near her temple and tuck it behind her ear. She smooths her hair over her shoulder once, blinking naturally with relaxed, slightly shy eyes.

7–10s: Looking straight into the lens for a beat, she does a quick, cute everyday side tongue-out expression—lightly peeking the tip of her tongue to one corner of her mouth for half a second—then immediately pulls it back with an easy, amused half-smile as her eyes flick toward the lower landing. Framing lags a fraction behind her movement as recording stops mid-step.

Camera, Operator Flaws & Exposure: Handheld ~26mm iPhone native front-camera lens, natural optical focus without heavy background blur, authentic iOS clarity and micro-contrast, subtle walking bob, and one brief autofocus hunt as loose hair moves across her cheek. Bright, clean, even overhead cool-neutral hallway lighting matching the exact exposure, highlights, and brightness of the reference photo from start to finish; crisp transparent air, zero haze, zero darkening or exposure drop, zero artificial beauty glow.

Audio: Completely silent protagonist; zero dialogue, zero speaking, zero narration, zero voice-over, zero singing, zero whispered words, zero music. Crisp soft footsteps on concrete stair tiles, light rustle of jacket fabric, a faint muffled door click from another floor, quiet fluorescent fixture hum, and natural stairwell room tone.
```

## Troubleshooting Persistent Blocks

1. **Image visual-classifier triage (Most common cause)**: High-angle downward selfies combined with unzipped outerwear, low-cut tops, or visible shorts trigger visual moderation independently of text. Advise **cropping the reference image to collarbone-up / head-and-shoulders** (or switching to an eye-level portrait) before re-running.
2. **Check screenshot overlays**: Replace screenshots containing UI icons, text, or watermarks with clean uncropped photos.
3. **Strict first-frame 3s jumps**: Generate a continuous 10s+ clip and trim in post, or crop frame 0 to match.
4. **Fallback to Version B (T2V)**: Switch cleanly to self-contained T2V if a specific photo keeps getting rejected after cropping.

## Gotchas

- **Frosted/hazy look (磨砂感)**: Caused by stacking `raw / low-key / heavy grain` on bright indoor videos; keep `crisp transparent air, zero haze, zero darkening or exposure drop`.
- **Scruffy UGC drift**: Never inject pilling clothes, smudged makeup, or nose redness into pure/sweet Douyin female prompts.
- **Over-describing outfits in Reference-Image mode**: Strip redundant garment/color/background words when the photo is already attached.
- **Leaving reference-image phrases in T2V prompts**: Always strip `from the reference image` / `matching the reference photo` in Version B.
