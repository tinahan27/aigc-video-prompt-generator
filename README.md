# AIGC Video Prompt Generator

A reusable Codex skill for turning a rough idea, story, or visual reference into a structured AI video prompt package.

## What it does

- Develops character portfolios, scene descriptions, and shot-by-shot timelines.
- Supports healing animation, social video concepts, product videos, and prompt redesigns.
- Includes positive and negative prompts, continuity guidance, and optional caption and audio notes.
- Provides reference templates for character sheets, video formulas, and healing anime stories.

The skill generates creative instructions; it does not itself render videos, publish posts, or guarantee results.

## Install

Copy this repository into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills
git clone https://github.com/tinahan27/aigc-video-prompt-generator.git ~/.codex/skills/aigc-video-prompt-generator
```

If a skill already exists at that path, back it up or choose another location before cloning. Restart Codex if needed for the skill to be discovered.

## Usage

Ask Codex to use the AIGC video prompt generator skill, then provide a concept and any useful constraints, such as duration, aspect ratio, audience, visual references, and intended video tool. For example:

> Use the AIGC video prompt generator skill to develop a 15-second vertical animated story about a grandmother sending homemade sweets to her granddaughter. Give me a character portfolio, a shot-by-shot timeline, and a complete prompt.

## Files

- `SKILL.md`: main instructions and decision tree.
- `references/`: supporting templates and examples.
- `agents/openai.yaml`: skill metadata.

## License

MIT. See [LICENSE](LICENSE).
