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
  <img src="assets/slide-cover.webp" width="880" alt="Clock-face rail title slide with a diagram showing trains meeting at a hub every half hour.">
</p>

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
  <img src="assets/slide-evidence.webp" width="880" alt="Example slide comparing three fictional rail timetables. Coordinated transfers save 31 minutes versus 14 minutes for faster trains.">
</p>

<p align="center">
  <img src="assets/slide-roadmap.webp" width="880" alt="Example 18-month rail rollout slide with a full-width track timeline across three phases: signaling and passing loops in months 1 to 9, timetable trial in months 10 to 14, and full :00/:30 synchronized service in months 15 to 18.">
</p>

## License and credits

[MIT](LICENSE). The visual review draws on [Taste Skill](https://github.com/Leonxlnx/taste-skill) by Leonxlnx and [Unslop](https://heydamir.design/unslop) by Damir Sokolovsky.
