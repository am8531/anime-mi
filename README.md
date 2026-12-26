# Anime Mi

An interactive 3D anime-style AI companion world built on the battle-tested engine of [`am8531/mi`](https://github.com/am8531/mi) — keeping `am8531/mi` completely untouched while carrying forward its proven on-device Android NPU (`Gemma 4 E2B` via LiteRT-LM + Qualcomm Hexagon SM8750), `EmbeddingGemma` semantic senses, emotion homeostasis, autonomous life, audio, and co-play foundation.

## Why This Repo Exists

- **Original `mi` stays preserved:** [`am8531/mi`](https://github.com/am8531/mi) remains frozen in its completed v5 state.
- **Side-by-side Android installs:** Configured with its own distinct Android package ID (`com.am8531.animemi`) and app name (`Anime Mi`), so you can install both **Mi** and **Anime Mi** simultaneously on the same phone with clean in-place updates.
- **Zero repeated bugs:** See [`LESSONS_LEARNED.md`](./LESSONS_LEARNED.md) and [`GEMINI.md`](./GEMINI.md) for every hard-won guardrail covering Android NPU/Gradle builds, shadow stability, 60 FPS WebGL, small-LLM grounding, emotion smoothing, and mobile portrait HUD layout.

## Local Development

```bash
npm install --legacy-peer-deps
npm run dev
```

## Verification

```bash
npx tsc --noEmit
npx tsx --test scripts/patch-android-plugins.test.ts src/brain/miV5SeasonsAndCoPlay.test.ts
npm run build
```
