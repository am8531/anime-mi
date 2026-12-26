# Lessons Learned from `am8531/mi` (Engineering Playbook for Anime Mi)

This repository starts from the battle-tested engine of [`am8531/mi`](https://github.com/am8531/mi) so we can build a completely new **Anime art style** (character rig/shaders, lighting, world, and UI) without ever re-encountering the subtle bugs we already solved across Windows dev, WebGL/R3F, and Samsung Galaxy S25 Ultra (Snapdragon 8 Elite / Hexagon SM8750 NPU).

---

## 1. Android Native AI & APK Build Guardrails

- **Exact Gradle Dependency Trio (DO NOT DRIFT):**
  - `com.google.ai.edge.litertlm:litertlm-android:0.20.1`
  - `com.google.ai.edge.litert:litert-npu-runtime-qualcomm:2.4.1` with **`transitive = false`**
  - `com.qualcomm.qti:qnn-runtime:2.52.0`
  - **Never** add a standalone `com.google.ai.edge.litert:litert`, `litert-api`, `litert-gpu`, or `mediapipe:tasks-retrieval` dependency — `litertlm-android:0.20.1` is the sole ABI-matched provider of `libLiteRt.so`.
- **Java Toolchain Split:** `litertlm-android:0.20.1` ships Java 25 bytecode (class version 69.0). Compile `:app` using **JDK 25** (`-Porg.gradle.java.installations.fromEnv=JAVA_HOME_25_X64`) while keeping `sourceCompatibility`/`targetCompatibility` at `JavaVersion.VERSION_21` (never set `options.release`).
- **`llama.cpp` Native Binary:** Always cross-compile with `-DANDROID_ABI=arm64-v8a`, `-DANDROID_PLATFORM=android-28`, `-DANDROID_STL=c++_static`, `-DGGML_CPU_KLEIDIAI=ON`, `useLegacyPackaging = true`, and `pickFirsts` for `**/libc++_shared.so` and `**/libLiteRt.so`.
- **EmbeddingGemma Safe Boot:** Load `embeddinggemma-2-740m.litertlm` on a dedicated 4 MB stack thread (`MiSensesInit`), validate the `LITERTLM` magic header and minimum size, isolate `litert_senses_cache/`, and default to CPU text-only safe boot unless an SM8750 NPU bundle is explicitly present.
- **In-Place APK Updates ("App not installed" bug):** GitHub Actions generates a brand-new random debug keystore on every run unless cached or injected, causing Android to reject updates over a previously installed APK. Always keep:
  1. Cached/secret deterministic debug keystore (`anime-mi-android-debug-keystore-v1` / `ANDROID_DEBUG_KEYSTORE_BASE64`).
  2. Monotonically increasing `versionCode` (`GITHUB_RUN_NUMBER`).
- **Side-by-Side Installation:** `anime-mi` uses package ID **`com.am8531.animemi`** (distinct from `com.am8531.mi`) across `.github/workflows/build-apk.yml`, `native/android/*.java`, `scripts/patch-android-plugins.mjs`, and `scripts/patch-android-plugins.test.ts`, so both apps install cleanly side-by-side on the same phone.
- **Gradle Repositories:** Only add `google()` and `mavenCentral()` in `android/build.gradle` (never `android/settings.gradle`), and route Maven Central through Google's mirror in CI (`maven-central.storage-download.googleapis.com`) to prevent HTTP 429 failures.

---

## 2. Three.js / React Three Fiber & Android WebGL Stability

- **Zero Per-Frame Allocations in `useFrame`:** Never call `new THREE.Vector3()`, `new THREE.Matrix4()`, `new THREE.Quaternion()`, or `new THREE.Color()` inside `useFrame`. Hoist reusable module-scoped scratch instances to maintain a locked 60 FPS on mobile GPUs.
- **Eliminate Android Shadow Flickering:** Flush ground shadow receivers at `y = 0` Z-fight on Adreno/mobile GPUs. Always offset slightly (`y = 0.012`), apply `polygonOffset`, `polygonOffsetFactor={-2}`, `polygonOffsetUnits={-2}`, keep the directional shadow camera frustum stable, and attenuate dynamic prop contact shadows smoothly with height (`computeDynamicContactShadow`).
- **DPR-Normalized Custom Shaders:** Any screen-space pattern, rim width, or ink outline in GLSL must account for `uPixelRatio` so 1× desktop monitors and 3×+ S25 Ultra displays look identical.
- **Canvas Screenshots / Polaroids:** Keep `<Canvas gl={{ preserveDrawingBuffer: true }}>` so `canvas.toDataURL()` / `drawImage(canvas)` never captures blank frames.
- **Lighting & Color-Space Calibration:** With `#include <colorspace_fragment>` and bright directional + hemisphere lights, pale off-white ground textures wash out to look like snow. Test every scene/season lighting palette directly in live WebGL and verify value contrast between character silhouette, ground, and sky.

---

## 3. On-Device Small LLM (Gemma 4 E2B NPU) Grounding & Personality

- **Never Intercept Real Chat with Canned Regex Replies:** If the user asks contextual questions (e.g., referencing an object behind Mi or continuing a game), route to the LLM instead of rigid keyword templates that break immersion.
- **Strict 3-Line Output Contract:** Format small-model replies as:
  ```text
  EXPR: <allowed_expression>
  ACTION: <allowed_action>
  SAY: <1-2 short natural lines>
  ```
  Include 2–3 concrete few-shot examples and enforce action guards so `ACTION: play_ball` only triggers for ball play and `ACTION: none` is used for normal chat.
- **Prevent Gloomy / `shy` Collapse & Echo Loops:** Small quantized models easily fall into repeating `"shy"` + melancholic phrasing. Explicitly prompt for shifting moods, forbid echoing recent chat phrases, and run an automatic **Anti-Echo Retry** (`temp=1.04`, `topK=56`) when token overlap against recent replies crosses threshold.
- **Single Source of Truth in `[LIVE SCENE]`:** Always derive sky, weather/season, current posture/activity, held items, and nearby objects directly from live store state so Mi never hallucinates non-existent props or contradicts what is visibly happening on screen.
- **Keep Verbose Turn Logging:** Log `[TURN START]`, `[LIVE SCENE PACKET]`, `[PROMPT CFG]`, `[LITERT-LM REQ/RES]`, `[PARSE OK]`, and `[ANTI-ECHO CHECK]` in the observatory/log so any on-device model misbehavior is immediately diagnosable.

---

## 4. Living Character Craft, Emotion Homeostasis & Audio Hygiene

- **Emotion Homeostasis (No Paradoxical Mood Snapping):** Smooth mood transitions with momentum/decay and greeting warmth homeostasis so the character never flips between joyful, deeply drowsy, and heavy solitude second-by-second. Always keep displayed emotion HUD and facial expression synced to the same resolved state.
- **Perceived Physical Weight:** Avoid floaty sinusoidal loops. Use damped springs for head tilts and leans, ballistic ocular saccades + vestibulo-ocular reflex (VOR) counter-lead, continuous blink curtains with lash rebound, punctuation-synced speaking micro-nods (`?` / `!`), curved 3D hand arcs, and 3-axis hair/cloth secondary motion.
- **Clean State Transitions:**
  - Picking up a new object must automatically dismiss/clear any previously held prop (such as a letter) so items never get stuck in her hands.
  - Gaze Focus HUD must prioritize actively held items and expire stale distant focus targets (e.g., after 8 s or once she walks far away).
  - Never let autonomous drawings pile on top of the exact same spot, and always allow clearing the easel/floor cleanly.
- **Single Audio Bus:** Route ambient BGM, music-box/event tracks, and mood-pitched voice blips through one `soundEngine` coordinator with clean crossfades so old and new tracks never play simultaneously.

---

## 5. Mobile-First Portrait HUD & Overlay Rules

- Respect `env(safe-area-inset-top/bottom/left/right)` on every edge-anchored control.
- On narrow portrait phones (360–412 px CSS width like S25 Ultra):
  - Constrain top-left HUD pills (`max-w-[calc(100vw-...)]`) so they never collide with top-right buttons.
  - Stack optional top-right status cards below the corner icon row (`mt-[48px] sm:mt-0`) instead of overlapping it.
  - Lift transient chips (Teach, Hug Offer, Errors) above the mobile action strip.
  - Automatically hide 3D-projected `SpeechBubble` and floating action docks whenever any drawer, modal, or postcard is open.
- Hook both browser `popstate` and Capacitor `App.backButton` to close the topmost overlay cleanly before exiting the APK.

---

## 6. Clean Art-Style Pivot Plan for Anime Mi

To build a completely new Anime look while keeping every hard-won system rock solid:

- **Keep Intact (Engine Core):**
  - `native/android/*`, `scripts/patch-android-plugins.mjs`, `.github/workflows/build-apk.yml`
  - `src/brain/*` (LLM adapters, Embedding Senses, Built-in Cortex, Emotion State, Memory, Autonomy, Agency)
  - `src/ai/*`, `src/audio/*`, `src/store/*` (core state & persistence)
- **Redesign Freely (New Anime Visual & UI Layer):**
  - Character rig, proportions, anime eyes/hair/cloth & toon/rim-light materials (`src/components/MiCharacterModel.ts` or a new VRM/GLB anime character controller + `src/scene/ChibiCharacter.tsx` replacement)
  - World environment, sky dome, lighting, shaders, and interactive props (`src/scene/*`)
  - HUD visual theme, typography, and motion (`src/ui/*`)
- **Always Stay Reversible:** Tag a git checkpoint (e.g., `backup-before-anime-art-v1`) before major visual rebuilds, and run `npx tsc --noEmit`, unit tests, `npm run build`, and live browser QA before every commit.
