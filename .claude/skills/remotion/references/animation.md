# Remotion Animation Recipes

All snippets assume:
```tsx
import {
  AbsoluteFill, useCurrentFrame, useVideoConfig, interpolate, spring, Sequence, Easing,
} from "remotion";
const frame = useCurrentFrame();
const { fps, width, height, durationInFrames } = useVideoConfig();
```

## Fade in / out over the whole clip

```tsx
const opacity = interpolate(
  frame,
  [0, 15, durationInFrames - 15, durationInFrames],
  [0, 1, 1, 0],
  { extrapolateLeft: "clamp", extrapolateRight: "clamp" }
);
return <AbsoluteFill style={{ opacity }}>{/* ... */}</AbsoluteFill>;
```

## Spring "pop" (scale up on entrance)

```tsx
const scale = spring({ frame, fps, config: { damping: 12, stiffness: 120 } });
return <div style={{ transform: `scale(${scale})` }}>Hi</div>;
```

## Slide up + fade (title reveal)

```tsx
const p = spring({ frame, fps, config: { damping: 200 } });
const y = interpolate(p, [0, 1], [60, 0]);
const opacity = interpolate(p, [0, 1], [0, 1]);
return <div style={{ transform: `translateY(${y}px)`, opacity }}>Title</div>;
```

## Staggered list (each item delayed)

```tsx
{items.map((item, i) => {
  const delay = i * 6; // frames
  const p = spring({ frame: frame - delay, fps, config: { damping: 200 } });
  const y = interpolate(p, [0, 1], [30, 0]);
  return (
    <div key={item} style={{ opacity: p, transform: `translateY(${y}px)` }}>
      {item}
    </div>
  );
})}
```

## Continuous rotation / loop

```tsx
const rotation = (frame / fps) * 90;          // 90°/sec
const bob = Math.sin((frame / fps) * Math.PI * 2) * 10; // 1Hz, ±10px
```
For a segment that repeats, wrap it in `<Loop durationInFrames={30}>...</Loop>`.

## Cross-scene structure with Sequence

```tsx
return (
  <AbsoluteFill style={{ backgroundColor: "#0b0b12" }}>
    <Sequence durationInFrames={45}><Intro /></Sequence>
    <Sequence from={45} durationInFrames={90}><MainPoint /></Sequence>
    <Sequence from={135}><Outro /></Sequence>
  </AbsoluteFill>
);
```

## Transitions between scenes

Use `@remotion/transitions` for polished wipes/fades/slides:

```tsx
import { TransitionSeries, linearTiming } from "@remotion/transitions";
import { fade } from "@remotion/transitions/fade";
import { slide } from "@remotion/transitions/slide";

<TransitionSeries>
  <TransitionSeries.Sequence durationInFrames={60}><SceneA /></TransitionSeries.Sequence>
  <TransitionSeries.Transition presentation={fade()} timing={linearTiming({ durationInFrames: 20 })} />
  <TransitionSeries.Sequence durationInFrames={60}><SceneB /></TransitionSeries.Sequence>
</TransitionSeries>
```

## Animated captions / subtitles

Prefer `@remotion/captions` (parse SRT/whisper output into caption tokens) and render per-word:

```tsx
// Highlight the currently-spoken word
const timeMs = (frame / fps) * 1000;
const active = captions.find((c) => timeMs >= c.startMs && timeMs < c.endMs);
```

For word-by-word "karaoke" highlight, interpolate each word's opacity/scale off its own start frame,
laid out with `@remotion/layout-utils` (`measureText`) to wrap lines predictably.

## Number counter

```tsx
const value = Math.round(
  interpolate(frame, [0, 60], [0, 1000], { extrapolateRight: "clamp" })
);
return <span>{value.toLocaleString()}</span>;
```

## Easing quick reference

```tsx
Easing.linear
Easing.ease
Easing.bezier(0.25, 0.1, 0.25, 1)     // standard "ease"
Easing.out(Easing.cubic)              // decelerate
Easing.in(Easing.quad)                // accelerate
Easing.inOut(Easing.ease)
```
Pass via `interpolate(..., { easing })`. For entrance motion, `spring` usually looks better than eased
`interpolate`.
