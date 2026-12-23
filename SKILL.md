---
name: portrait-prompt-safe-craft
description: Standalone compliant prompt writer for Douyin aesthetic portrait photography (T2I / ref edit) and Muse short-video generation (dual-mode Reference-Image / I2V and Text-to-Video / T2V, plus Seedance, Sora, Veo, Kling, Runway). Combines false-positive-safe neutral everyday fashion phrasing, reference-image outfit delegation, self-contained T2V descriptions, exposure-matched I2V lighting, non-locked subject/scene referencing vs. optional first-frame alignment, 10s-to-3s multi-clip editing, 9:16 vertical pacing, candid OOTD framing, natural micro-expressions, 35mm realism, and strictly no-dialogue diegetic audio. Use for Douyin portraits, Muse dual-version prompts, fixing falsely blocked portrait prompts, or animating reference portraits cleanly (抖音氛围感生图、Muse短视频提示词、参考图版、文生视频版、双版本、防误杀生图、图生视频防拦截、曝光对齐、多段剪辑首帧对齐、同人同景同衣不锁首帧、9:16自拍运镜、日常OOTD穿搭、素颜毛孔真实感、无对白环境音).
---

# Portrait Prompt Safe Craft

Standalone prompt-crafting skill for **compliant Douyin aesthetic portrait images** and **Muse short-video generation (Reference-Image / I2V and Text-to-Video / T2V)**. Designed specifically for everyday OOTD fashion, candid micro-expressions, 9:16 vertical pacing, and 35mm indie-film realism while using neutral fashion and cinematography wording that avoids automated safety-filter false positives. Strictly for benign, non-explicit everyday portrait and lifestyle content.

## When to Use

  - Generating candid Douyin-style aesthetic portrait photos (9:16 vertical or 4:3) with everyday OOTD fashion, natural lighting, and lived-in indoor or street atmospheres.
  - Writing pure-positive single-box prompts for Muse (and Seedance, Sora, Veo, Kling, Runway) in **Reference-Image (I2V / Subject-Scene Ref)** mode, **Text-to-Video (T2V)** mode, or **both versions side by side**.
  - Fixing benign everyday portrait or fashion prompts that were falsely blocked by an automated safety filter.
  - Designing natural micro-expression arcs, exposure-matched I2V lighting, handheld smartphone selfie framing, smooth low-angle vertical tilt-up shots, or multi-clip editing sets.

## Core Principles

1.  **False-positive-safe editorial phrasing**: Strictly non-explicit. Replace automated-classifier trigger words with plain, neutral everyday fashion and cinema-directing terms.
2.  **Reference-image outfit delegation in I2V**: In image-to-video workflows, the generator already reads clothing directly from the uploaded reference photo. Repeating stacked garment or body keywords in text causes unnecessary moderation blocks. Anchor outfits cleanly as `wearing the exact outfit and styling from the reference image`.
3.  **Dual-mode support (Reference-Image vs. Text-to-Video)**:
      - **Version A — Reference-Image Mode (I2V / Subject-Scene Ref)**: Delegate identity, hair, outfit, and setting cleanly to the uploaded photo and lock exposure to match the reference photo's real brightness.
      - **Version B — Text-to-Video Mode (T2V)**: Omit every phrase referencing an uploaded image (`from the reference image`, `matching the reference photo`). Instead, explicitly specify ordinary everyday facial features, hairstyle, natural unretouched matte skin texture, neutral everyday OOTD clothing (cut, matte fabric, layering, color — still avoiding false-positive triggers), concrete lived-in setting, and self-contained lighting/exposure.
      - **Delivery default**: Output Version A when the user attaches a photo, Version B when given only a text premise with no photo, and **both separate copy-ready code blocks** whenever the user asks for both versions (参考图 + 文生视频 / 双版本).
4.  **Exposure lock to the reference photo in I2V**: Always match the lighting prompt to the actual brightness of the uploaded reference photo. For bright, well-lit indoor photos, explicitly lock `Bright, clean, even natural indoor room lighting matching the exact exposure, highlights, and warm-neutral brightness of the reference photo from start to finish; zero darkening or exposure drop`. Reserve `slightly underexposed / low-key / rich dark shadows` strictly for genuinely dim, moody, or night reference photos (and use whichever brightness matches the scene mood in T2V).
5.  **Flexible reference mode (Subject/Scene Consistency vs. First-Frame Alignment)**:
      - **Subject/Scene Reference (Default when the user does not need frame 0 locked)**: Anchor consistency globally using `featuring the exact same person, face, hairstyle, outfit, and background setting from the reference image`. Omit `starting from her opening pose in the reference image` so the opening shot size, angle, and pose can start freely with the desired camera move.
      - **First-Frame Alignment (Only when the user explicitly locks frame 0 to the uploaded image)**: In strict I2V where frame 0 must match the reference photo, never force a sudden shot-size or pose jump (for example, from a low-angle full-body photo straight into a 45-degree seated medium close-up) inside a short 3-second clip, as abrupt morphing in the first second causes distortion and visual-classifier false positives. Prefer generating a continuous 10-second clip and trimming 3-second segments in post, or feed a cropped upper-body/close-up frame (or a clean frame grabbed from the 10-second clip) as frame 0 for each short clip.
6.  **Pure-positive single-box structure (Muse-ready)**: Modern single-box generators read negative lists positively if pasted into the same prompt box. Omit `Negative Prompt:` by default; only add a compact static-artifact Negative Prompt when the user explicitly asks for a dual-box workflow.
7.  **Zero "Pink Elephant" motion prohibitions**: Never put motion verbs such as `turning around`, `reversing direction`, `U-turn`, `stepping back`, or `morphing scenery` anywhere in the prompt. Describe trajectories and geography strictly positively.
8.  **Anti-AI-face and natural skin realism**: Anchor ordinary everyday bone structure, unshaped natural eyebrows, fine visible facial pores across cheeks and nose, and subtle natural skin imperfections (faint uneven tone, soft under-eye creases, unpainted natural lips). Avoid cosmetic polish words (`flawless`, `smooth`, `ultra-detailed`).
9.  **Single-instance identity lock**: Explicitly state `Only ONE main subject is present in the foreground` so background patrons or reflections never clone the protagonist.

## High-False-Positive Keyword Audit

Before finalizing any portrait image, I2V, or T2V prompt, replace common automated-classifier triggers with clean neutral equivalents:

  - `bare skin` -> `natural, unretouched matte complexion` or `realistic matte skin texture with fine visible pores`
  - `intimate moment` -> `quiet unscripted evening moment` or `relaxed everyday moment`
  - `sexy / seductive / revealing` -> `confident, poised, self-assured` or `warm, charming, playful`
  - `half-lidded / smirk` (when stacked with close-ups) -> `calm, composed gaze` and `subtle knowing smile`
  - Stacked garment or pose words (`mini dress`, `sheer stockings`, `stiletto heels`, `crouched`, `arms raised overhead`) -> in I2V use `wearing the exact outfit and styling from the reference image` and `starting from her opening pose in the reference image` (only when locking frame 0); in T2V use neutral everyday wording (`casual layered everyday outfit`, `matte ribbed knit top`, `open cropped cardigan`, `neatly tailored silhouette`, `relaxed upright standing / poised seated posture`)
  - Body-focused camera moves -> standard cinematography moves (`low-angle vertical tilt-up from floor-level framing to eye-level close-up`)

## Mode 1: Douyin Aesthetic Portrait Images (T2I / Reference Edit)

Write one concise, copy-ready English paragraph (80-150 words) in a code block covering five elements in order:

1.  **Format and camera angle**: Default `vertical 9:16` (or `horizontal 4:3` if requested), camera height, and framing (`arm's-length smartphone front-camera selfie` or `low-angle full-body indoor portrait`).
2.  **Identity and candid realism**: Preserve natural everyday facial features, loose wispy hair, realistic matte skin texture with fine visible pores, and a relaxed unposed expression.
3.  **Natural posture**: Relaxed upright standing, poised seated stance, or casual handheld selfie posture.
4.  **Neutral everyday OOTD fashion**: Describe layering, fabric, cut, and color plainly (`casual layered everyday outfit`, `neatly tailored silhouette`, `matte ribbed knit top`, `open cropped cardigan`).
5.  **Lived-in setting, practical light, and clean frame**: Concrete everyday background details (dim café, convenience store aisle, cozy bedroom, warm music room), practical ambient lighting, subtle low-light sensor grain, and `clean image with no text or UI overlays`.

## Mode 2: Muse Douyin Short-Video Prompts (Reference-Image / I2V & Text-to-Video / T2V, 4-Part Pure-Positive)

Default duration is **10 seconds** (`Duration: 10 seconds`); honor explicit user durations (such as `3 seconds` for multi-clip edits or `12 seconds`). Only remind the user to match cropped/extracted first frames when using strict first-frame lock on 3-second close-up clips. Keep each prompt concise (140-260 words) in English inside a code block, followed by a brief 1-2 line Chinese director's note. When producing both versions, label them clearly as **参考图版（I2V / 主体场景参考）** and **文生视频版（T2V）** with independent copy-ready code blocks.

Build every video prompt in this 4-part order:

1.  **Premise & Framing**:
      - Anchor in `Raw unedited vertical 9:16 smartphone front-camera selfie footage` (for selfie vlogs) or `Raw observational East Asian indie film footage (handheld 35mm cinema realism, quiet unscripted moment)` (for third-person mood clips).
      - Lock solo foreground headcount (`Only ONE person is present in the foreground`).
      - **Version A — Reference-Image Mode (I2V / Subject-Scene Ref)**:
        - **Non-locked first frame (Subject/Scene Reference)**: `featuring the exact same person, face, hairstyle, outfit, and background setting from the reference image`
        - **Locked first frame (Strict I2V)**: `wearing the exact outfit and styling from the reference image` (with frame 0 matching the reference pose and framing)
      - **Version B — Text-to-Video Mode (T2V)**:
        - No reference-image wording. Write the full safe visual description inline: subject (ordinary everyday East Asian woman/man, age, natural unshaped eyebrows, messy stray hair, realistic matte skin texture with fine visible pores and subtle natural imperfections, unpainted natural lips), neutral everyday OOTD clothing (layered matte fabrics, relaxed everyday cut, restrained colors), and concrete lived-in background details.
      - Specify aspect ratio (`9:16` default for Douyin) and duration.
2.  **Timeline (0-10s or user-specified duration)**:
      - Divide into 2-4 sequential micro-expression beats using authentic, restrained everyday gestures: subtle head tilt, tucking a stray hair strand behind the ear, slow hair sweep over the shoulder, relaxed shoulder shift, natural blinking, playful half-wink, shy dimpled smile, or calm composed gaze.
      - When locking frame 0 in Version A, start strictly consistent with the reference image's actual framing and pose; in Version A non-locked or Version B (T2V), open freely on the desired shot size and pose. Keep camera moves physically achievable (handheld wrist micro-sway, gentle push-in, or smooth continuous vertical tilt-up).
3.  **Camera, Exposure & Color**:
      - Specify lens feel (`~26mm smartphone front lens` for selfies, `35mm`, `50mm`, or `85mm 35mm-film lens` for third-person portraits) and consistent camera orientation.
      - **Version A (I2V)**: Match exposure strictly to the reference photo (`zero darkening or exposure drop` for bright photos; slightly underexposed low-key ambient light with rich dark shadows for dim/night photos).
      - **Version B (T2V)**: Specify self-contained practical lighting matching the scene mood (bright even indoor daylight OR slightly underexposed low-key ambient side light with rich dark shadows), with zero reference-photo mentions. Always preserve fine organic film or sensor grain and zero artificial front beauty glow.
4.  **Audio (No Dialogue by Default)**:
      - Always include: `Completely silent protagonist; zero dialogue, zero speaking, zero narration, zero voice-over, zero singing, zero whispered words, zero music.` (Users can layer Douyin BGM cleanly in post.)
      - List 3-5 concrete diegetic room sounds (matte knit fabric rustle, soft ice clink, refrigerator hum, subtle wood creak, calm indoor room tone).

## Troubleshooting Persistent Blocks

If a generator still blocks a clean prompt:

  - Check whether the uploaded reference photo is a social-media screenshot with UI icons, comment text, or watermarks, and advise switching to a clean, uncropped photo without overlays.
  - If using strict first-frame I2V, check whether a 3-second clip is forcing a sharp jump from a low-angle full-body photo to a seated medium/close-up; switch to a 10-second continuous take (then trim in post) or crop the reference image to match the target framing.
  - Keep every prompt strictly within compliant everyday fashion and portrait boundaries.

## Gotchas

  - **Leaving reference-image phrases inside T2V prompts**: Words like `from the reference image` or `matching the reference photo` confuse text-only generators when no image is uploaded; always strip them cleanly in Version B (T2V).
  - **Applying low-key dark lighting to bright reference photos**: Writing `underexposed / low-key / dim` on a bright indoor photo causes an immediate brightness drop after frame 0; always match the reference photo's true brightness.
  - **Over-describing outfits in I2V**: Listing every garment piece in text when a reference image is already attached increases false-positive risk without improving visual accuracy; delegate to the reference photo in Version A and describe neutrally only in Version B (T2V).
  - **Forcing shot-size jumps in strict first-frame 3s I2V clips**: Only when frame 0 is strictly locked, align frame 0's framing with the prompt's opening shot (or generate a smooth 10s continuous clip and cut 3s segments in post).
  - **Hidden trigger words in realism boilerplate**: Benign photography words like `bare skin` or `intimate close-up` often trip strict classifiers in indoor evening scenes; use `natural unretouched matte complexion` and `tight close-up` instead.
