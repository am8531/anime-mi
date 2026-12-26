# Permanent Workspace Rules (`anime-mi`)

Read `LESSONS_LEARNED.md` before making major architectural, Android, LLM, or WebGL changes.

## Protected Native Android & CI Files
- **DO NOT modify** `native/android/MiLiteRtLlmPlugin.java`, `native/android/MiLiteRtSensesPlugin.java`, `native/android/MiLlamaServerPlugin.java`, `scripts/patch-android-plugins.mjs`, or `.github/workflows/build-apk.yml` unless explicitly asked.
- Keep package ID strictly at `com.am8531.animemi` so Anime Mi installs side-by-side alongside `com.am8531.mi` without conflicts.

## Android AI Runtime & Native Build Pins
- Keep `litertlm-android:0.20.1`, `qnn-runtime:2.52.0`, and `litert-npu-runtime-qualcomm:2.4.1` with `transitive = false`.
- Never add a standalone `com.google.ai.edge.litert:litert` dependency.
- Keep `llama.cpp` on `-DANDROID_STL=c++_static`.
- Preserve deterministic debug keystore signing (`anime-mi-android-debug-keystore-v1` / `ANDROID_DEBUG_KEYSTORE_BASE64`) and monotonic `versionCode` so Android APK updates install cleanly in-place.

## Three.js / React Three Fiber Performance & Stability
- Keep Three.js / React Three Fiber animations at 60 FPS with zero per-frame allocations (`new THREE.Vector3`, `Matrix4`, `Quaternion`, `Color`, etc.) inside `useFrame`.
- Use `polygonOffset` (`factor: -2, units: -2`) on ground shadow receivers to prevent Android GPU shadow flickering.
- Keep `<Canvas gl={{ preserveDrawingBuffer: true }}>` for clean live Polaroid / screenshot capture.

## Reversibility
- Always make every change fully reversible: before any major edits, create a git backup tag or branch checkpoint, and never delete or overwrite work without a way to restore it.

## Required Verification
- Always run `npx tsc --noEmit`, relevant unit tests, and `npm run build` after edits before finishing.
