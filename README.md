<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="assets/logo-dark.webp">
    <source media="(prefers-color-scheme: light)" srcset="assets/logo-light.webp">
    <img src="assets/logo-light.webp" width="160" alt="">
  </picture>
  <h1>Slideshow</h1>
  <p>An agent skill for building and editing standalone HTML slide decks. <a href="skills/slideshow/SKILL.md">Read the skill</a></p>
</div>

<p align="center">
  <picture>
    <source media="(prefers-reduced-motion: no-preference)" srcset="assets/slide-cover.gif">
    <img src="assets/slide-cover.webp" width="880" alt="How a subsea cable is repaired. A cut in the cable exposes its inner fibers.">
  </picture>
</p>

<p align="center">Example deck on subsea cable repair.</p>

## Install

```sh
npx skills add eduardo-de-bastiani/slideshow-skill
```

## Usage

Pretty simple. Ask your agent to use Slideshow or type `/slideshow` in your chat.

## Features

- One HTML file that plays offline.
- Clean layouts that fit projectors and wide screens.
- Slide builds you can step through with a keyboard, mouse, or clicker.
- Motion with reduced-motion support and [guidance for embedded demos](skills/slideshow/references/demo-video.md).
- Targeted edits that preserve your manual changes. The [optional patch helper](skills/slideshow/scripts/patch_html.py) uses Python 3.8+.

<p align="center">
  <img src="assets/slide-evidence.webp" width="880" alt="Simulated traffic falls from 100% of normal to 20% after a cable break and recovers to 70% after rerouting.">
</p>

<p align="center">
  <img src="assets/slide-roadmap.webp" width="880" alt="Three steps to repair a subsea cable: locate the fault, recover the cable, then splice and test it.">
</p>

## License and credits

[MIT](LICENSE). The visual review draws on [Taste Skill](https://github.com/Leonxlnx/taste-skill) by Leonxlnx and [Unslop](https://heydamir.design/unslop) by Damir Sokolovsky.
