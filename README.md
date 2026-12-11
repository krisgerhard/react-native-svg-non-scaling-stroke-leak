# react-native-svg: `vectorEffect="non-scaling-stroke"` leaks a `CGPath` on every draw (iOS)

A minimal Expo app (SDK 58, React Native 0.88.2, New Architecture) with
react-native-svg 15.16.2.

## What it shows

`App.tsx` draws 100 `<Path>` elements with `vectorEffect="non-scaling-stroke"`
in one `<Svg>` and flips their stroke color on a 16 ms timer, so they redraw
about 40 times a second. On iOS, every draw of every path leaks one `CGPath`
(160 bytes). `-[RNSVGRenderable renderLayerTo:rect:]` replaces its local `path`
with a copy from `CGPathCreateCopyByTransformingPath`, which the caller owns, and
never releases it:

```objc
if (_vectorEffect == kRNSVGVectorEffectNonScalingStroke) {
  path = CGPathCreateCopyByTransformingPath(path, &svgToClientTransform);
  CGContextConcatCTM(context, CGAffineTransformInvert(svgToClientTransform));
}
```

(`apple/RNSVGRenderable.mm`, lines 522–525 in 15.16.2.)

A static screen leaks one path per element and stops there, so the app keeps
redrawing to make the leak grow.

Controls:

- **Redraws:** how many times the paths have redrawn.
- **non-scaling-stroke:** on by default; off draws the same paths with
  `vectorEffect="none"`.
- **unparsable d:** adds `<Path d="L0 0" vectorEffect="non-scaling-stroke" />`,
  which has no move-to and doesn't parse. It isn't needed for the leak: it checks
  that a fix copes with a NULL path.
- **Pause / Resume:** stops and restarts the redraws.

## Run

Needs macOS with Xcode and an iOS simulator, CocoaPods, and Node 22.13 or
newer in 22.x, 24.3 or newer in 24.x, or 26 or newer (the Node versions that
`expo` and `react-native` support).

```sh
npm ci
npx expo run:ios
```

`package.json` lists react-native-svg in `expo.autolinking.ios.buildFromSource`,
so it compiles from `node_modules/react-native-svg` rather than a precompiled
build. To try a fix, edit
`node_modules/react-native-svg/apple/RNSVGRenderable.mm` and run
`npx expo run:ios` again.

## Measure the leak

With `leaks` from the Xcode command line tools, while the app runs on a
simulator:

1. Optional, for allocation stacks: relaunch the app with malloc stack logging.
   It loads the bundle from the dev server that `npx expo run:ios` started.

   ```sh
   xcrun simctl terminate booted com.example.nonscalingstrokeleak
   SIMCTL_CHILD_MallocStackLogging=1 xcrun simctl launch booted com.example.nonscalingstrokeleak
   ```

2. Find the process: `pgrep -f reactnativesvgnonscalingstrokeleak.app`
3. Tap **Pause** and save a baseline: `leaks <pid> --outputGraph=base.memgraph`
4. Tap **Resume**, wait 10 s, tap **Pause** and save another:
   `leaks <pid> --outputGraph=after.memgraph`
5. List the new leaks: `leaks after.memgraph --diffFrom=base.memgraph`
6. Switch **non-scaling-stroke** off and repeat steps 3 to 5 twice.

The first round with the switch off can list a few paths left from the round
with it on. `leaks` scans memory conservatively, so some paths that leaked
earlier are only reported by a later scan; they have the same allocation stack
as the leaks with the switch on. In the run below, the first round with it off
listed 6 `CGPath` (960 bytes) and the second listed none. The `none` row under
Actual is that second round.

## Expected

No new leaks with **non-scaling-stroke** on, the same as with it off.

## Actual

One leaked `CGPath` per path per redraw with **non-scaling-stroke** on. Debug
build, iPhone 17 Pro simulator (iOS 26.5), about 10 s per round:

| `vectorEffect` | Redraws | New leaks | Leaked bytes |
| --- | --- | --- | --- |
| `non-scaling-stroke` | 405 | 40,163 `CGPath` | 6,426,080 |
| `none` | 412 | 0 | 0 |

Every leaked path has the same allocation stack:

```
-[RNSVGSvgView drawRect:]
-[RNSVGSvgView drawToContext:withRect:]
-[RNSVGRenderable renderTo:rect:]
-[RNSVGGroup renderLayerTo:rect:]
-[RNSVGGroup renderGroupTo:rect:]
-[RNSVGNode traverseSubviews:]
-[RNSVGRenderable renderTo:rect:]
-[RNSVGRenderable renderLayerTo:rect:]
CGPathCreateMutableCopyByTransformingPath
```

With **unparsable d** on, 15.16.2 logs `UnexpectedData: L0 0` (a red box in a
debug build) and keeps running.
