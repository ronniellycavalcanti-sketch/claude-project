---
name: remotion
description: >-
  Create, edit, and render videos programmatically with Remotion (React + TypeScript for video).
  Use whenever the user wants to build a video, animation, motion graphics, animated captions/subtitles,
  logo intro, explainer, vertical Reel/Short/TikTok, kinetic typography, lower thirds, or to render a
  Remotion composition to MP4/WebM/GIF. Covers scaffolding a project, Compositions, the frame-based
  animation model (useCurrentFrame, interpolate, spring), Sequences/Series, audio/video/image assets,
  the Remotion Studio, the embeddable Player, and CLI + programmatic rendering.
---

# Remotion — Programmatic Video with React

Remotion renders videos frame by frame from React components. Every frame is a React render at a
specific point in time, and Remotion stitches the frames into a video with a headless browser +
ffmpeg. The mental model that matters most: **your component is a pure function of the current
frame**. Given the same frame, it must always draw the same thing — no randomness without a seed,
no wall-clock time, no un-awaited async.

## When to use this skill

- Building any video/animation from a prompt or from data.
- Editing an existing Remotion project (`remotion.config.ts`, `src/Root.tsx`, compositions).
- Adding captions, transitions, audio, or B-roll to a Remotion video.
- Rendering a composition to a file (MP4/WebM/GIF/PNG sequence/still).
- Embedding a video in a web app with `@remotion/player`.

## Core workflow

1. **Scaffold or locate the project.**
   - New project: `npx create-video@latest` (pick a template, e.g. "Blank" or "Hello World").
   - Existing: find the entry point — usually `src/index.ts` calling `registerRoot(RemotionRoot)`,
     and `src/Root.tsx` holding the `<Composition>` list.

2. **Register a Composition.** Every renderable video is a `<Composition>` inside `RemotionRoot`
   with an `id`, dimensions, `fps`, and `durationInFrames`. See `references/core-apis.md`.

3. **Animate as a function of the frame.** Use `useCurrentFrame()` + `interpolate()`/`spring()`.
   Never animate with CSS transitions/`setTimeout`/`requestAnimationFrame` — those are wall-clock
   based and will not render deterministically. See `references/animation.md`.

4. **Preview in the Studio.** Run `npx remotion studio` for a live, scrubbable preview while editing.

5. **Render.** `npx remotion render <CompositionId> out/video.mp4`, or render programmatically with
   `@remotion/renderer`. See `references/rendering.md`.

## Non-negotiable rules

1. **Determinism.** A component must render identically for a given frame. Seed any randomness with
   `random("seed")` from `remotion`; never use `Math.random()`, `Date.now()`, or `new Date()`.
2. **Drive time from `useCurrentFrame()`**, not from CSS animations or timers.
3. **Assets live in `public/`** and are referenced with `staticFile('name.png')`, not raw relative
   paths or imports for large media.
4. **Wrap async work** (fonts, data fetches, image measurement) in `delayRender()` /
   `continueRender()` so the renderer waits for it. Always `continueRender` (and handle errors).
5. **Use `<AbsoluteFill>`** for full-frame layers and stacking; it's a `position:absolute; inset:0`
   flexbox container.
6. **Shift time with `<Sequence>`** (`from`/`durationInFrames`) or lay out clips back-to-back with
   `<Series>`. Inside a `<Sequence>`, `useCurrentFrame()` is rebased to that sequence's start.
7. **Prefer `<OffthreadVideo>`** over `<Video>` for embedding video during rendering (more reliable
   frame extraction); use `<Video>` only when you specifically need real-time playback behavior.
8. **Match `durationInFrames`/`fps`** to the content. Vertical social = 1080×1920; standard = 1920×1080;
   common fps = 30 (or 60 for very smooth motion).
9. **Keep components pure and typed.** TypeScript throughout; pass typed props via
   `defaultProps`/`calculateMetadata` rather than hardcoding.
10. **Interpolate with clamping.** Default `interpolate` extrapolates linearly forever; pass
    `{ extrapolateLeft: 'clamp', extrapolateRight: 'clamp' }` unless you want the overshoot.

## Licensing note

Remotion is source-available under its own license (see `LICENSE.md` in a Remotion project). Individuals
and small teams can use it for free, but companies above a size threshold need a company license. If the
user is building commercially, point them to https://remotion.dev/license — don't assume it's MIT.

## Reference files

- `references/core-apis.md` — Composition, hooks, interpolate, spring, Sequence/Series, assets.
- `references/animation.md` — practical animation recipes (fade, slide, spring pop, stagger, captions).
- `references/rendering.md` — CLI rendering, programmatic rendering, the Player, config & tips.
