# Cinematic AI Director

An AI film-director app for character-consistent cinematic video production, built for the **Grimdark Codex** channel (@GrimDarkCodex40k).

## What it does

- **Character DNA** — locked character profiles (appearance, proportions, weapons, behaviour) with 7-slot reference sheets, checked against every generation
- **Art Style Lock** — one enforced visual standard across a whole production
- **Story engine** — screenplay breakdown into scenes with a story-state chain and a continuity supervisor
- **Combat choreographer** — fights staged on a grid: every beat carries x/y coordinates and facing for each fighter, validated by an action-state engine (no teleports, no broken chains)
- **Spatial staging map** — a top-down battlefield view with tokens, facing arrows and weapon reach, stepped beat by beat
- **Storyboard director** — approved scenes and fights become ordered shots (max one 10-second clip each), positions locked in
- **Still-first generation** — every clip starts from an approved still frame, then animates; QC rated 1–5, keep 3 or better
- **Production Studio** — final timeline of approved clips, a visual blocking layer stepped clip by clip, assembly manifest, audio plan and a 10-gate export check

## This repository

This repo hosts the public showcase page (`index.html`) — a display copy of the app with the Ratslayer project baked in, including an interactive demo of the Episode 1 sewer ambush staged on the combat grid. The live working app (with saved projects and generation) runs in Muse.

Current production: **Gotrek & Felix — Ratslayer**, 3 episodes × 115 clips.
