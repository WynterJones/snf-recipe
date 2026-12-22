# Phase 1 — World & Scroll

> **Goal:** The world shows up behind the words and changes as you scroll. Follow `spec/scene.md`.

---

## Scope

1. **Rough it in.** Grey shapes, the real camera, the real scroll, all beats. Show the user every beat as a picture before polishing one.
2. **The scroll map:** one shot per beat, separate phone shots, held still around each beat, recomputed on resize.
3. **Polish:** materials, light, weather, the colour rule. Then the dark layer between scene and words.
4. **Stills:** a script that exports one frame per beat plus the opening view in two sizes.
5. **Loading order:** still first, scene after load on desktop, scene on first input on phones.
6. **Fallbacks:** no JavaScript, no WebGL, lost context, reduced motion.
7. **A section menu** that shows where you are. A thin progress bar on small screens.
8. **Chapter pictures**, if you're using them.

If `stack.scene` is `stills`, do steps 2, 3, 4, 6 and 7 with crossfading pictures.

---

## Exit Gate

- [ ] `AC-P1-01`: The first view paints from an image and text, and no 3D file loads on a phone until the first input.
- [ ] `AC-P1-02`: A real wheel gets from the headline to the footer without the page being held, snapped or moved.
- [ ] `AC-P1-03`: Text passes 4.5:1 over the brightest frame behind it, at every beat, on both sizes.
- [ ] `AC-P1-04`: All four fallbacks show every word and every picture, with no dead controls.
- [ ] `AC-P1-05`: Any number the scene draws matches the number on the page.
- [ ] `AC-P1-06`: 95% of frames arrive in under 20 ms during a full scroll on an ordinary, idle laptop.
- [ ] `AC-P1-07`: Every scene change is a visible move that follows the scroll both ways, and reduced motion turns them all off.

Set `phases.P1: passed`.
