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
    <source media="(prefers-reduced-motion: no-preference)" srcset="assets/subsea-grid.gif">
    <img src="assets/subsea-grid.webp" width="880" alt="Six slides on subsea cable repair showing a cable break, cable layers, a backup route, simulated traffic recovery, the repair sequence, and a ship lifting the cable.">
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

## License and credits

[MIT](LICENSE). The visual review draws on [Taste Skill](https://github.com/Leonxlnx/taste-skill) by Leonxlnx and [Unslop](https://heydamir.design/unslop) by Damir Sokolovsky.
