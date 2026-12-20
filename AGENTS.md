# How To Implement FFT

HarmonyOS smart watch codelab: an iterative radix-2 Cooley-Tukey FFT written in pure ArkTS, applied to live microphone audio or a built-in signal generator, with four `Swiper` pages: a log-frequency dBFS spectrum on a `Canvas`, a peak readout (frequency with parabolic interpolation, bin, level, note name, error against the generated tone), an `ArcList` of settings (source, signal, window, N, hop, main thread or TaskPool) and diagnostics (timings, on-device self-test, twiddle-table benchmark). Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]`, round 466x466 layout |
| Language | ArkTS with ArkUI, Stage model, single page with a `Swiper` |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`) |
| Kits | Audio Kit (`AudioCapturer`), ArkTS (`taskpool`), ArkUI (`ArcList`, `Swiper`, `Canvas`), Ability Kit (`abilityAccessCtrl`), Basic Services Kit (`systemDateTime`) |
| Permissions | `ohos.permission.MICROPHONE` (requested at runtime only when the microphone source is chosen) |
| Third-party packages | None; local unit tests import `@ohos/hypium` |
| Tested on | Not deployed to a device; README states it was only compiled and unit-tested |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/dsp/` | `Fft.ets` (radix-2 DIT with bit-reversal and twiddle tables, `NaiveFft` baseline, `SUPPORTED_SIZES` 256 to 4096), `Window.ets` (Rectangular, Hann, Hamming, Blackman, coherent gain), `Spectrum.ets` (dBFS, peak with parabolic interpolation), `FftSelfTest.ets` (eight numerical checks) |
| `entry/src/main/ets/audio/` | `FrameAssembler.ets` (ragged S16LE chunks to fixed N-sample frames with hop), `SignalGenerator.ets` (sine, two-tone, harmonic, chirp, noise), `MicSource.ets` (mono `AudioCapturer`, tries 44100 then 16000 Hz, permission request) |
| `entry/src/main/ets/engine/` | `FftEngine.ets` (frame, window, FFT, spectrum), `FftTask.ets` (`@Concurrent` TaskPool path that drops frames when busy), `FftWorkerCache.ets` (per-worker engine cache), `AnalyzerController.ets` (source wiring, timing, stats) |
| `entry/src/main/ets/common/` | `types.ets` (enums, `PEAK_MIN_HZ`), `Clock.ets` (nanosecond uptime clock), `Format.ets`, `Theme.ets` (`SAFE_SQUARE`), `SpectrumStore.ets` |
| `entry/src/main/ets/components/` | `SpectrumCanvas`, `PeakReadout`, `ControlsPanel`, `DiagnosticsPanel` |
| `entry/src/main/ets/pages/Index.ets` | `Swiper` hosting the four pages; starts the controller in `aboutToAppear`, stops it in `aboutToDisappear` |
| `entry/src/test/FftTest.ets` | Local hypium tests: self-test at every supported N, windows, scaling, `FrameAssembler` |

## How the analyzer works

- `dsp/` imports only its own files (no `@kit.*`, `@ohos.*` or ArkUI). Keep it that way; it is the portable part of the codelab.
- Tables are built once per `Fft` instance; nothing is allocated per frame. Changing source, N or hop calls `controller.restart`.
- A `@Concurrent` function may only use imported or local variables, so the per-worker engine cache lives in its own module (`FftWorkerCache.ets`) and is reached through an import.
- The TaskPool path drops a frame when the previous one is still running and counts it; do not turn that into a queue.
- The app starts on the synthetic source, so it runs on the emulator without a microphone or permission.
- Do not name a component callback `onSizeChange` (clashes with `CustomComponent`); the canvas uses `onFrameSizeChange`.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
