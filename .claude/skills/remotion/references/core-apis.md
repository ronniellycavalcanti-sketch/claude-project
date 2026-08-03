# Remotion Core APIs

## Project entry points

```ts
// src/index.ts
import { registerRoot } from "remotion";
import { RemotionRoot } from "./Root";

registerRoot(RemotionRoot);
```

```tsx
// src/Root.tsx
import { Composition } from "remotion";
import { MyVideo } from "./MyVideo";

export const RemotionRoot: React.FC = () => {
  return (
    <>
      <Composition
        id="MyVideo"              // referenced by the CLI/renderer
        component={MyVideo}
        durationInFrames={150}    // 5s at 30fps
        fps={30}
        width={1920}
        height={1080}
        defaultProps={{ title: "Hello" }}
      />
    </>
  );
};
```

- `id` must be unique and URL-safe; it's what you pass to `remotion render <id>`.
- `defaultProps` are the initial, type-checked props. Editable live in the Studio's right panel.
- `calculateMetadata` lets you derive `durationInFrames`, dimensions, or props dynamically
  (e.g. set duration from an audio file's length or from fetched data) before rendering.

## Time & config hooks

```tsx
import { useCurrentFrame, useVideoConfig } from "remotion";

const frame = useCurrentFrame();                       // 0-based current frame
const { fps, durationInFrames, width, height } = useVideoConfig();
const seconds = frame / fps;
```

## interpolate — map a frame range to a value range

```tsx
import { interpolate } from "remotion";

const opacity = interpolate(frame, [0, 30], [0, 1], {
  extrapolateLeft: "clamp",
  extrapolateRight: "clamp",
});

// Multi-stop (fade in, hold, fade out)
const o = interpolate(frame, [0, 20, 130, 150], [0, 1, 1, 0], {
  extrapolateLeft: "clamp",
  extrapolateRight: "clamp",
});

// Custom easing
import { Easing } from "remotion";
const x = interpolate(frame, [0, 60], [0, 500], {
  easing: Easing.bezier(0.25, 0.1, 0.25, 1),
  extrapolateRight: "clamp",
});
```

## spring — natural, physics-based motion

```tsx
import { spring, useCurrentFrame, useVideoConfig } from "remotion";

const frame = useCurrentFrame();
const { fps } = useVideoConfig();

const scale = spring({
  frame,
  fps,
  config: { damping: 200 },   // higher damping = less bounce
  // from: 0, to: 1,          // defaults 0 -> 1
  // durationInFrames: 30,    // optional: fit the spring to a duration
});
```

Combine `spring()` (0→1 progress) with `interpolate()` to map onto real units:
```tsx
const progress = spring({ frame, fps, config: { damping: 12 } });
const translateY = interpolate(progress, [0, 1], [80, 0]);
```

## Layout: AbsoluteFill

```tsx
import { AbsoluteFill } from "remotion";

<AbsoluteFill style={{ backgroundColor: "#0b0b12", justifyContent: "center", alignItems: "center" }}>
  {/* centered content, fills the whole frame */}
</AbsoluteFill>
```

Stack layers by rendering multiple `<AbsoluteFill>` siblings (later = on top).

## Sequence — shift a child in time

```tsx
import { Sequence } from "remotion";

// Child mounts at frame 30, lasts 60 frames. Inside it, useCurrentFrame() starts at 0.
<Sequence from={30} durationInFrames={60}>
  <Title />
</Sequence>
```

- `from` can be negative to start mid-animation.
- Omit `durationInFrames` to run until the composition ends.
- `layout="none"` removes the default absolute-fill wrapper (use when you don't want positioning).

## Series — back-to-back clips

```tsx
import { Series } from "remotion";

<Series>
  <Series.Sequence durationInFrames={40}><Intro /></Series.Sequence>
  <Series.Sequence durationInFrames={90}><Body /></Series.Sequence>
  <Series.Sequence durationInFrames={40} offset={-10}><Outro /></Series.Sequence>
</Series>
```

`offset` overlaps/gaps a clip relative to the previous one.

## Assets

Put files in `public/` and reference with `staticFile`:

```tsx
import { Img, Audio, OffthreadVideo, staticFile } from "remotion";

<Img src={staticFile("logo.png")} />
<Audio src={staticFile("music.mp3")} volume={0.6} />
<OffthreadVideo src={staticFile("broll.mp4")} />
```

- `<Img>` — waits for the image to load before rendering the frame (unlike a raw `<img>`).
- `<Audio>` — `volume` can be a number or a function `(f) => ...` for fades; `startFrom`/`endAt` trim.
- `<OffthreadVideo>` — preferred for embedding video during render; `<Video>` for player-like playback.
- Remote URLs work too, but local `public/` assets render fastest and most reliably.

## Async work: delayRender / continueRender

```tsx
import { delayRender, continueRender } from "remotion";
import { useEffect, useState } from "react";

const [handle] = useState(() => delayRender("Loading data"));
useEffect(() => {
  fetchData()
    .then(() => continueRender(handle))
    .catch((e) => { console.error(e); continueRender(handle); });
}, [handle]);
```

The renderer blocks the frame until every outstanding handle is continued (default timeout 30s;
raise via `delayRenderTimeoutInMilliseconds`).

## Fonts

Use `@remotion/fonts` or `@remotion/google-fonts` and await loading inside `delayRender`, or load a
local font via `@remotion/fonts`:

```tsx
import { loadFont } from "@remotion/google-fonts/Inter";
const { fontFamily } = loadFont();  // then style={{ fontFamily }}
```

## Randomness

```tsx
import { random } from "remotion";
const jitter = random(`particle-${i}`) * 10; // deterministic per seed
```
