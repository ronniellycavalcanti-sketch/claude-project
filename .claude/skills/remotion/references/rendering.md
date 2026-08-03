# Remotion: Studio, Rendering & Player

## Live preview — Remotion Studio

```bash
npx remotion studio           # opens the visual editor (scrub, tweak props, pick compositions)
```

## Render from the CLI

```bash
# Render a composition to MP4 (entry point auto-detected from package.json / src/index.ts)
npx remotion render <CompositionId> out/video.mp4

# Explicit entry point
npx remotion render src/index.ts <CompositionId> out/video.mp4

# WebM / GIF / still frame
npx remotion render <CompositionId> out/video.webm --codec=vp8
npx remotion render <CompositionId> out/video.gif --codec=gif
npx remotion still  <CompositionId> out/frame.png --frame=30

# Pass input props (override defaultProps)
npx remotion render <CompositionId> out/video.mp4 --props='{"title":"Launch"}'
npx remotion render <CompositionId> out/video.mp4 --props=./props.json

# Common flags
--concurrency=4                 # parallel frames (defaults to a fraction of CPU cores)
--frames=0-59                   # render a subrange
--scale=2                       # supersample for crisp output
--jpeg-quality=90               # frame capture quality
--log=verbose                   # debug a failing render
```

Available codecs include `h264` (default MP4), `h265`, `vp8`/`vp9` (WebM), `gif`, `prores`, and
`mp3`/`aac`/`wav` for audio-only.

## Render programmatically (`@remotion/renderer`)

Use in a Node script, an API route, a queue worker, or a Lambda. Node/server only — not the browser.

```ts
import { bundle } from "@remotion/bundler";
import { renderMedia, selectComposition } from "@remotion/renderer";
import path from "node:path";

const serveUrl = await bundle({
  entryPoint: path.resolve("src/index.ts"),
  // webpackOverride: (c) => c,
});

const inputProps = { title: "Rendered from Node" };

const composition = await selectComposition({
  serveUrl,
  id: "MyVideo",
  inputProps,
});

await renderMedia({
  composition,
  serveUrl,
  codec: "h264",
  outputLocation: "out/video.mp4",
  inputProps,
  // onProgress: ({ progress }) => console.log(`${Math.round(progress * 100)}%`),
});
```

- `selectComposition` resolves `calculateMetadata` (dynamic duration/props) before rendering.
- `renderStill({ ... , frame })` renders a single frame to an image.
- For scale, render on **AWS Lambda** (`@remotion/lambda`) or **Cloud Run** (`@remotion/cloudrun`);
  same `renderMedia`-style API against a deployed function/service.

## Embed in a web app — the Player

`@remotion/player` plays a composition live in the browser (no server render needed):

```tsx
import { Player } from "@remotion/player";
import { MyVideo } from "./MyVideo";

<Player
  component={MyVideo}
  durationInFrames={150}
  fps={30}
  compositionWidth={1920}
  compositionHeight={1080}
  inputProps={{ title: "Hello" }}
  controls
  loop
  style={{ width: "100%" }}
/>;
```

Use `@remotion/player`'s `PlayerRef` to control playback (`play`, `pause`, `seekTo`) and listen for
events. The Player is for *preview/playback in a browser*; use the renderer to produce a file.

## Debugging a failing render

- `--log=verbose` shows browser console output and where a frame hung.
- A render that hangs at "Rendering frame X" usually means an unresolved `delayRender()` — ensure
  every `delayRender` handle is `continueRender`ed, and raise the timeout if a fetch is slow.
- Blank frames often mean an asset path is wrong: use `staticFile()` and keep files in `public/`.
- Non-deterministic output (flicker) means wall-clock time or unseeded `Math.random()` leaked in.
- If a video looks choppy or misaligned, switch `<Video>` → `<OffthreadVideo>`.

## Config file

`remotion.config.ts` sets Studio/CLI defaults (not used by `@remotion/renderer`):

```ts
import { Config } from "@remotion/cli/config";

Config.setVideoImageFormat("jpeg");
Config.setConcurrency(4);
Config.setOverwriteOutput(true);
```
