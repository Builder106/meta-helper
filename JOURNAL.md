# JOURNAL: MetaHelper

> random notes on decisions, pivots, bugs, and whatever else is worth remembering later.
> newest stuff at the top.

## 2026-11-06: bumped CI to macos-15 and added offline Node diagnostics #ci #decision

GitHub retired `macos-14` breaking the KMP/iOS jobs, bumped both to `macos-15`.

added a small stdlib-only Node.js diagnostic toolkit alongside the project (no external deps): regex log-anomaly clustering (`--fail-on`), in-memory Markdown runbook search (`docs/runbooks`), bounded one-shot verify runner, and offline prerequisite checks.

## 2026-10-24: launched static whiteboard site on Vercel #decision

built and deployed the Astro whiteboard site (`web/`) to `meta-helper.vercel.app` with a readable transcript for smaller screens/reduced motion (using browser speech synthesis for sample demos, not live app recordings) and kept Blender/Glaxnimate sources in the repo.

## 2026-10-03: relaxed Gradle warning mode and moved Android CI to x86_64 #fix #decision

Gradle 9.8.0 emits deprecation warnings from AGP 9.4.1 and KGP 2.4.20 plugin internals, so i switched `org.gradle.warning.mode` from `fail` to `all`. also made the Mac checkout source-only for Android while keeping Android CI on x86_64 Linux.

## 2026-09-12: added Azure SSML technical narration and audio review #decision #iteration

backend splits responses into verbatim-code and explanation blocks via Azure SSML (Aria voice), bumping the code-line pause from 180 ms to 300 ms after an OpenAI audio review noted rushed code lines (4/5 naturalness).

## 2026-09-07: set up Coolify and substantive Android emulator tests #decision #fix

made Android `connectedCheck` actually test the gallery replay flow and `MediaStore` `Download/Meta AI` detection.

also installed Coolify on the Linux ARM64 host (bound to localhost 8000/6001/6002 behind nginx), generated its Ed25519 key, and manually restored the missing `private_keys` row at ID `0` after Coolify hit a null `getPublicKey()` crash (haven't cut over from Render yet).

## 2026-09-01: restored Android KMP target and upgraded backend to Java 26 #fix #decision

Android CI couldn't resolve `:shared` because it only published common + iOS variants, added the Android KMP target back (`expect`/`actual` fixes) while leaving Android/shared/iOS on Java 21 toolchains and bumping the Spring Boot 4.1.1 backend to Java 26 + Gradle 9.7.1.

## 2026-08-21: swapped edge-tts subprocess for Azure Speech Java SDK #decision

replaced Python `edge-tts` subprocess calls with the official Azure Speech Java SDK (`24 kHz` MP3s, needing `AZURE_SPEECH_KEY` and `AZURE_SPEECH_REGION`) so the backend container doesn't have to install Python anymore.

## 2026-06-17: handled Render cold starts and Gemini 503 retries #incident

live app kept saying "I had trouble analyzing that image" whenever `gemini-3.5-flash` threw a transient `503 UNAVAILABLE` :/ added backoff retries (`1.5s`, `3s`) plus fallback to `gemini-2.5-flash-lite` (cold-start + retry takes ~92s vs Android's 120s timeout, warm returns in ~10-25s).

## 2026-06-16: first end-to-end spoken answer from real glasses #milestone #incident

got a LeetCode photo all the way from Meta AI (`Download/Meta AI/`) -> Android -> Render -> Gemini -> TTS -> ~390 KB MP3 in 28s!

had to untangle a whole stack of first-run issues to get there:
- `MainActivity` was looping straight into the Meta AI app because a leftover DAT `Permission.CAMERA` check bounced without a real `APPLICATION_ID`! deleted that flow so the foreground service starts right after normal Android permissions.
- AGP 8.x refused JDK 26 locally so Gradle daemon is pinned to JDK 21 in `~/.gradle/gradle.properties`.
- `gemini-3-pro-preview` returned `429 limit: 0` on free tier, switched default to `gemini-3.5-flash` (`GEMINI_MODEL`).

retired the dead `StreamSession` capture code (`mwdat-camera`) for `GalleryWatcher`, leaving playback gated on `isGlassesConnected` as a small polish item (Replay works fine).

## 2026-06-14: fixed CI import crash, missing ffmpeg, and reframed as coding helper #incident #milestone

first CI push caught `VisionService` crashing on import when `GOOGLE_API_KEY` wasn't set (deferred client init to `None`), missing `ffmpeg` for `pydub` tests, and `from fastapi.testclient import TestClient` getting collected by `pytest` as a `Test*` class :/

reframed the README from generic "describe surroundings" to what the prompt actually does: solving C/programming problems from Meta Ray-Ban photos.

## 2025-12-19: prompt drifted to C programming and pivoted to gallery polling #pivot #incident

across the Dec 2025 sprint, the Gemini prompt evolved from generic descriptions to Discrete Math to C programming with spoken code rules, while `StreamSession` got dropped the same day for `GalleryWatcher` (`MediaStore` polling) and `APPLICATION_ID` stayed stuck at `"0"`. started backend-first (`vision.py` -> `tts.py` -> `audio.py` gain) on Python 3.13 + Render before touching Android or the Meta SDK.
