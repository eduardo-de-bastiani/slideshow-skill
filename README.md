<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="<img width="640" height="504" alt="logo-dark" src="https://github.com/user-attachments/assets/2ebce32c-0711-40fd-a17a-ef91a610fa43" />
    <source media="(prefers-color-scheme: light)" srcset="<img width="640" height="504" alt="logo-light" src="https://github.com/user-attachments/assets/d5f14fd6-7c79-4afe-aa17-04094d05392c" />
    <img src="docs/previews/logo-light.webp" width="160" alt="">
  </picture>
  <h1>Slideshow</h1>
  <p>An agent skill for building and editing standalone HTML slide decks. <a href="skills/slideshow/SKILL.md">Read the skill</a></p>
</div>

Stuck on a class presentation? Drowning in quarterly numbers? Need to explain something tricky in five minutes? Give Slideshow your notes, outline, or data, and tell it who’s in the room.

## Install

Install for Claude Code, Codex, Gemini CLI, Antigravity, or another [supported agent](https://github.com/vercel-labs/skills/blob/main/docs/agents.md).

```sh
npx skills add eduardo-de-bastiani/slideshow-skill
```

## Usage

Pretty simple. Ask your agent to use Slideshow. If your agent supports skill slash commands, type `/slideshow`.

## Slide decks created with the Slideshow skill

Download a standalone HTML file to present offline or share it with your agent as a reference.

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: no-preference)" srcset="<img width="1752" height="660" alt="subsea-grid" src="https://github.com/user-attachments/assets/aa62a0d9-3fa5-4de3-801b-79a9b4d7e798" />
    <img src="docs/previews/subsea-grid.webp" width="880" alt="Six slides on subsea cable repair showing a cable break, cable layers, a backup route, simulated traffic recovery, the repair sequence, and a ship lifting the cable.">
  </picture>
</p>

<p align="center">Example deck on subsea cable repair. <a href="assets/subsea-cable-repair.html">Standalone HTML</a></p>

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: no-preference)" srcset="<img width="1752" height="660" alt="orbit-grid" src="https://github.com/user-attachments/assets/9631b4ae-833b-4a0f-a106-4fbb0b1c4ccf" />
    <img src="docs/previews/orbit-grid.webp" width="880" alt="Six slides showing how a satellite reaches a higher circular orbit with two burns and a coast along an elliptical path.">
  </picture>
</p>

<p align="center">Example deck on how a satellite changes orbit. <a href="assets/satellite-orbits.html">Standalone HTML</a></p>

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: no-preference)" srcset="<img width="1752" height="660" alt="quarter-grid" src="https://github.com/user-attachments/assets/c5393d42-c9b4-448e-b574-e155cbb5d83b" />
    <img src="docs/previews/quarter-grid.webp" width="880" alt="Six slides reviewing a fictional game studio’s quarterly revenue, player trends, gross margins, and decisions for the next quarter.">
  </picture>
</p>

<p align="center">Example deck on quarterly results at a game studio. <a href="assets/quarterly-results.html">Standalone HTML</a></p>

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: no-preference)" srcset="<img width="1752" height="660" alt="memory-grid" src="https://github.com/user-attachments/assets/32eae286-3601-4c56-8fae-a06c2e715af2" />
    <img src="docs/previews/memory-grid.webp" width="880" alt="Six slides showing how malloc finds and splits free blocks, how free makes a block available again, and how fragmentation limits contiguous space.">
  </picture>
</p>

<p align="center">Example deck on memory allocation in C. <a href="assets/memory-allocation.html">Standalone HTML</a></p>

All decks were made with Slideshow skill and Gemini 4 Neon High.

## Features

- One HTML file that plays offline.
- Clean layouts that fit projectors and wide screens.
- Slide builds you can step through with a keyboard, mouse, or clicker.
- Motion with reduced-motion support and [guidance for embedded demos](skills/slideshow/references/demo-video.md).
- Targeted edits that preserve your manual changes. The [optional patch helper](skills/slideshow/scripts/patch_html.py) uses Python 3.8+.

## License and credits

[MIT](LICENSE). The visual review draws on [Taste Skill](https://github.com/Leonxlnx/taste-skill) by Leonxlnx and [Unslop](https://heydamir.design/unslop) by Damir Sokolovsky.
