# Layoutly — Cinematic Studio v4

This version replaces the procedural Three.js/GLB scene with a cinematic MP4 background based on the approved dark luxury digital-studio visual direction.

## Run
npm install
npm run dev

## Build
npm run build

The hero video is scrubbed by page scroll using GSAP ScrollTrigger. The MP4 is self-contained in `public/studio-cinematic.mp4` and the poster fallback is `public/studio.jpg`.
