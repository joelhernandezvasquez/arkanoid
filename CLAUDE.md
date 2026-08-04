# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project status

This repository is a **pre-implementation** Arkanoid/Breakout game. The goal (per `README.md`, written in Spanish) is to build the game with HTML, CSS, and JavaScript so people can play it in the browser. No game code exists yet — the repository currently contains only game assets and a spec-driven workflow setup.

## Spec-driven workflow

This project uses custom slash-command skills (`.agents/skills/`) to go from idea to implementation:

- **`/spec <description>`** — Interactively designs a spec through clarifying questions, then writes it to `specs/NN-slug.md` (the `specs/` directory doesn't exist yet; the first spec will create it). Specs start in `Draft` state. Never writes code.
- **`/spec-impl <NN-slug>`** — Implements a spec, but only once its state is `Approved`. Creates a git branch `spec-NN-slug`, then implements the plan step by step, pausing for review after each step.

When asked to build a feature for this game, follow this flow rather than writing code directly: a spec should exist and be approved before implementation begins. Do not implement a spec that is still in `Draft`.

## Assets

- `assets/spritesheet-breakout.png` — the sprite sheet image.
- `assets/spritesheet.js` — defines sprite/frame coordinates into the sheet and loader helpers:
  - `SPRITES` — static rects for `paddle`, `ball`, and `blocks.<color>` (colors: `gray`, `red`, `yellow`, `cyan`, `magenta`, `hotpink`, `green`).
  - `EXPLOSION_FRAMES` — 4-frame animation per color, `EXPLOSION_DURATION` (150ms) controls playback speed.
  - `loadSpritesheet(cb)` — loads the PNG once into an offscreen canvas (`ssImg`) and queues/fires callbacks; must complete before drawing.
  - `drawFrame(ctx, frame, x, y, w, h)` / `drawSprite(ctx, name, x, y, w, h)` — blit a frame/sprite onto a canvas context. `drawSprite` resolves block sprites via a `block_<color>` name prefix (e.g. `block_red`).
- `assets/sounds/` — `ball-bounce.mp3`, `break-sound.mp3`.

Any game code built against these assets must call `loadSpritesheet` before the first draw, since `drawFrame`/`drawSprite` are no-ops until the sheet has loaded.

## Language

The README and spec skill are written in Spanish, and specs follow whatever language the initiating prompt uses. Match the existing language of a file when editing it.
