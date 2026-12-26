---
name: aigc-video-prompt-generator
description: Generate AIGC video prompt packs from ideas, references, screenshots, links, or rough story concepts. Use when Codex needs to write AI video prompts, character portfolios, positive/negative prompts, office/product/anime/healing scene prompts, shot-by-shot timelines, first-frame anchors, image-to-video prompts, or prompt survey workflows for tools such as Runway, Kling, Veo, Sora, Luma, Seedance, Hailuo, Pika, or Wan.
---

# AIGC Video Prompt Generator

## Core Workflow

Turn a user idea or reference into a production-ready prompt pack. Prefer concrete scene direction over generic style keywords.

1. Identify the request type:
   - Character portfolio
   - Complete video prompt
   - Shot-by-shot timeline
   - Positive/negative prompt split
   - Redesign of an existing prompt
   - Reference analysis from image/video/link
   - Healing Japanese anime / hand-painted animation
   - UGC/product/commercial video
   - Cinematic narrative or viral social short

2. Extract or infer the brief:
   - Concept, emotional goal, target platform, duration, aspect ratio
   - Main subject or character
   - Setting and background
   - Visual style
   - Camera language
   - Motion beats
   - Preservation constraints
   - Failure risks

3. Output a prompt pack in this order unless the user asks for a shorter answer:
   - Title
   - Video concept
   - Caption when useful
   - Character portfolio
   - Background setting
   - Positive prompt
   - Negative prompt
   - Plot
   - Timeline with shots
   - Camera and motion notes
   - Audio notes
   - Complete one-piece prompt

4. If the user provides an image or video reference:
   - Describe only visible, verifiable details.
   - Preserve identity, outfit, pose language, emotion, color palette, and lighting.
   - If the media cannot be fully viewed, clearly say what is verified and what is inferred.

5. If the user asks to redesign:
   - Keep the original structure and transformation logic.
   - Replace subject, setting, props, and plot while preserving style, pacing, and mechanism.
   - Keep timing exact if the user provided timestamps.

## Writing Rules

- Write like a director, not a keyword list.
- Use one main action per shot.
- Put identity locks and negative prompts explicitly.
- For image-to-video, avoid redescribing the whole image. Emphasize motion, camera movement, timing, and what must stay unchanged.
- For multi-shot videos, keep each shot 2-3 seconds unless the user specifies otherwise.
- Use English prompts by default for model compatibility, but Chinese explanations are fine when the user writes in Chinese.
- Avoid saying "in the style of" living artists. Use descriptive substitutes such as "hand-painted nostalgic Japanese anime", "watercolor background", "soft cel animation", or "warm slice-of-life fantasy".
- For copyrighted or platform references, analyze structure and visible traits; do not copy exact protected characters.

## Decision Tree

### Character Portfolio

Use when the user asks for a character, reference sheet, portfolio, or recurring identity.

Use a concise, image-first output by default: the character sheet, a short identity lock, and one reusable prompt with a compact negative prompt. Do not attach the full video-prompt pack or repeat positive and complete prompts unless requested.

Read [references/character-portfolio-template.md](references/character-portfolio-template.md) for the user's preferred visual layout: hero portrait, zoomed-out outfit turnarounds, zoomed-in hair/eye details, and clearly distinct expressions. Keep identity fixed across distances and expressions. Include a compact labeled color palette by default; pose studies are optional when space permits.

Describe visible traits; treat unseen views and clothing as extrapolations. Preserve user-stated age without assigning it to other reference subjects. Use story role and setting only when relevant to the request.

### Video Prompt

Use when the user asks for a video idea, timeline, full workflow, or prompt for Runway/Kling/Veo/etc.

Always include:
- Global style
- Character or subject lock
- Setting lock
- Shot timeline with timestamps
- Motion per shot
- Camera per shot
- Audio notes when useful
- Negative prompt

### Healing Japanese Anime

Use when the user wants cozy, healing, Japanese anime, countryside, school commute, garden, matcha, grandma, flowers, train, or soft slice-of-life videos.

Use:
- Hand-painted nostalgic Japanese anime
- Watercolor background
- Soft cel animation
- Warm morning sunlight or golden hour
- Gentle first-person or quiet observational camera
- Domestic/natural sounds
- No dialogue unless requested

See `references/healing-anime-patterns.md` for reusable structures.

### Viral / Social AIGC

Use when the user wants something "viral", "like X/TikTok/Reel", "AIGC workflow", or "based on this post".

Check:
- Visual hook in first 1-2 seconds
- Clear transformation or surprise mechanism
- One readable action per shot
- Strong repeated anchor: hand, pencil, phone, portal, door, object, or character
- Fast but legible edits

See `references/video-prompt-formulas.md`.

## Output Templates

Load these references only when needed:

- `references/video-prompt-formulas.md`: general video formulas, survey fields, viral checks, shot list patterns.
- `references/character-portfolio-template.md`: reusable character portfolio layout and prompt sections.
- `references/healing-anime-patterns.md`: cozy Japanese anime structures and timeline language.
