# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

"The Way and The Walk" is a static website for a father-son spiritual development program. It presents a 4-year curriculum (Years 1 and 2 have full assignments) with monthly themes, scripture study, and activities. The site is hosted on GitHub Pages at wayandwalk.org (configured via `CNAME`).

## Development

No build system, dependencies, or tooling required. To preview locally:

```bash
python3 -m http.server 8000
```

## Architecture

The entire application lives in a single file: `index.html`. It contains embedded CSS (`<style>`), embedded JavaScript, and all HTML markup.

**CSS** uses CSS custom properties defined in `:root` for the color palette (stone, earth, warm-cream, parchment, gold, sage, rust) and responsive typography via `clamp()`.

**JavaScript** is vanilla ES6+. Monthly assignments live in one 12-entry array per year (`year1Months`, `year2Months`), combined in the `curriculum` object and keyed by year. `currentYear` sets which year opens by default. Each month entry has:
- `title` / `way` — monthly title and key idea
- `assignment` — list of `{ who, text }` (Dad, Son, or Dad & Son); Year 1 uses `assignment_dad` / `assignment_son` instead
- `oneOnOne` — list of steps for the Dad/Son 1:1
- `versesIntro` / `verses` — scripture heading and list of `{ ref, text }`
- `questions` — questions for the 1:1
- `group` — group discussion, a string or a list of strings
- `walk` — practical action item

To add a year: add its array, register it in `curriculum`, add a button to `#yearNav`, and update `currentYear` and the initial active button and heading.

The JS renders curriculum content dynamically when a user selects a year or month tab. It also handles navigation highlighting and the mobile hamburger menu.

**Sections** (in document order): Navigation → Hero → About/Vision → Schedule/Commitment → Resources → Monthly Curriculum
