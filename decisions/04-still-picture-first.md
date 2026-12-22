# ADR 04 — Still Picture First

## Status
Accepted (Core)

## Context
A 3D library plus shaders is a lot to load before anybody's read a word. The first build of the reference site started the scene straight away. It looked great on a laptop and scored 66 for performance on the phone test.

## Decision
1. The first view is a real frame of the scene, saved as an image, with the headline over it.
2. The scene compiles in the background and fades in over that picture when it's ready.
3. Desktop starts it after the page has loaded. Phones start it on the first touch or scroll.
4. Every beat has its own still. They're also what you get with no JavaScript, no WebGL or reduced motion.

## Consequences
- The phone score went to 100, and the picture's identical, so nobody can tell.
- You need a script that exports the stills. Run it after every scene change or the fade gives you away.
- One set of pictures covers four different fallbacks.
