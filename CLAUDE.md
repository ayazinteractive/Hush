# Hush

macOS menu bar app: a per-app volume slider. CoreAudio process taps mute an app's
direct output and replay it at the chosen level — no kernel driver, no virtual audio
device, no admin install.

The source is heavily commented and the "why" for each design decision lives next to
the code. This file holds only what the code cannot say for itself.

## Build

```sh
./build.sh              # builds Hush.app in the repo root
./build.sh --install    # also replaces /Applications/Hush.app and launches it
```

There is **no Xcode project on purpose** — `build.sh` assembles the bundle by hand.
TCC only needs a signed bundle carrying `NSAudioCaptureUsageDescription`, and a
generated `Info.plist` is smaller than a checked-in `.xcodeproj`. Edit `build.sh`,
not project settings.

`swift build` alone produces a bare binary that **cannot get the audio permission** —
TCC grants to bundles, not loose executables. Always go through `build.sh`.

## Testing an audio change

There is no unit-test target; the interesting behaviour is a real-time callback on
CoreAudio's thread. Verify by hand:

```sh
./build.sh --install
/Applications/Hush.app/Contents/MacOS/Hush --tapfmt
```

`--tapfmt` creates a real tap against the first playing app and prints its stream
format — the only way to exercise the float32 guard in `AppTap` without dragging a
slider. It must be run from **inside the installed bundle**, otherwise it has no
capture permission.

## Constraints that will bite

- **`render()` runs on CoreAudio's real-time thread.** `AudioDeviceCreateIOProcIDWithBlock`
  is passed a nil queue, so the block is invoked directly. It must not allocate, lock,
  take a Swift runtime path that can allocate, or call Obj-C. Gain crosses the boundary
  through `Atomic<Float>`, not a property.
- **macOS 15 minimum**, driven by `Synchronization.Atomic`. Process taps themselves only
  need 14.2 — if the atomics get replaced, the floor can drop.
- **Swift language mode is pinned to v5** in `Package.swift`. CoreAudio IOProc blocks are
  not Sendable-clean and never will be; do not "fix" this by moving to v6.
- Taps assume **float32** buffers. `AppTap` guards the format and bails on anything else.
- Version and build number come from `git describe --tags` — **tag before building a
  release**, or the bundle ships claiming 0.0.0.
- A running copy holds its own bundle open; `--install` `pkill`s it first. Replacing
  `/Applications/Hush.app` any other way while it runs leaves a half-written bundle.

## State

`UserDefaults` under `dev.ayazint.hush` — per-bundle-ID volumes, a muted set, and a
`didAutoEnableLogin` flag so Launch at Login is asserted once rather than re-enabled on
every launch. Clearing state: `defaults delete dev.ayazint.hush`.
