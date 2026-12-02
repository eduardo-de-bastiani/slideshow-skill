# Slideshow

An Agent Skill ([`SKILL.md`](skills/slideshow/SKILL.md)) to build standalone, offline HTML slide decks from an outline or revise an existing local `.html` file in place.

## Installation

Run project-scoped commands from the consuming project's root:

- **Cross-client (project):** `npx skills add eduardo-de-bastiani/slideshow-skill`
- **Cross-client (global):** `npx skills add eduardo-de-bastiani/slideshow-skill -g`
- **Gemini CLI (workspace):** `gemini skills install https://github.com/eduardo-de-bastiani/slideshow-skill.git --path skills/slideshow --scope workspace`
- **Codex native:** Ask `$skill-installer Install https://github.com/eduardo-de-bastiani/slideshow-skill/tree/main/skills/slideshow`, then invoke `$slideshow`.
- **Manual:** Install into `.agents/skills/slideshow` (or `~/.agents/skills/slideshow` user-wide) without overwriting:

```sh
slideshow_clone="$(mktemp -d)"
git clone https://github.com/eduardo-de-bastiani/slideshow-skill.git "$slideshow_clone/slideshow-skill"
mkdir -p .agents/skills
test ! -e .agents/skills/slideshow &&
  cp -R "$slideshow_clone/slideshow-skill/skills/slideshow" .agents/skills/slideshow
```

## Usage

Reference `$slideshow` in Codex or describe your task in any Agent Skills client.

**Build an offline HTML deck from an approved outline:**

```text
Use the slideshow skill to build a self-contained, offline HTML deck at docs/talk.html from the outline below. Keep the surface minimal, wire keyboard, left-click, and clicker navigation through unified slide/build steps, and verify offline in a browser.

[Paste approved outline, audience, and context]
```

**Revise a specific slide in an existing local HTML deck:**

```text
Use the slideshow skill to update slide 4 in docs/talk.html: fit the headline on two lines and update the architecture caption for this release. Read the current file first, make a scoped in-place edit preserving manual changes elsewhere, and verify the diff and slide in the browser.
```

## Features

- **Minimal, responsive stage:** Shows only a 2 CSS px bottom progress bar and quiet one-based slide number. Scales from 16:9 with letterboxing on narrower projectors and adaptive width on wider screens ([`direction.md`](skills/slideshow/references/direction.md), [`engineering.md`](skills/slideshow/references/engineering.md)).
- **Builds, mouse, and clickers:** Unifies `slide + build` state (`#slide`, `#slide.build`) across keyboard, plain left-click, and qualified hardware clickers.
- **Offline, motion, and video:** Single `.html` file (inline SVG, data URLs) for `file://` playback, content-subordinate motion with reduced-motion support, and demo video capture/pause guidance ([`demo-video.md`](skills/slideshow/references/demo-video.md)).
- **Scoped edits:** Re-reads the target HTML each turn to preserve manual edits; optional SHA-256-checked UTF-8 helper ([`patch_html.py`](skills/slideshow/scripts/patch_html.py)) verifies the baseline digest before writing (not race-free against simultaneous writers).

## Prerequisites

- **Modern browser:** Playback, viewport checks, and offline `file://` verification.
- **Python 3.8+ (stdlib only):** Optional, for [`patch_html.py`](skills/slideshow/scripts/patch_html.py).
- **Browser/media tools:** Optional, for demo video capture or automated checks.

## Credits and license

Visual review criteria in [`direction.md`](skills/slideshow/references/direction.md#art-direction-and-visual-review) draw on [Taste Skill](https://github.com/Leonxlnx/taste-skill) by Leonxlnx and [Unslop](https://heydamir.design/unslop) by Damir Sokolovsky. MIT License; see [`LICENSE`](LICENSE) and [`skills/slideshow/LICENSE`](skills/slideshow/LICENSE).
