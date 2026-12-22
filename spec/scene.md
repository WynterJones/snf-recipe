# The Scene

One world, one fixed picture behind the page, one camera position per beat. The reader scrolls a normal document, and the scene follows.

---

## 1. Scroll to Camera

- Each beat's element names its shot. Each shot is a full description of the view: where the camera stands, what it looks at, how wide the lens is, where the subject sits on screen, and every world value (how many houses, how many lit windows, how thick the fog).
- Find each shot's scroll position from its element: the point where the beat is centred on desktop, or where its words sit at the foot of the screen on a phone. Recompute whenever the page's size changes.
- Between two shots, blend every value with a smooth curve. Hold still for a short stretch around each beat, so nothing's moving while somebody's reading.
- Blend counts by ratio, not in a straight line. Going from 1 to 1,200 in even steps looks like nothing, then everything.
- The picture chases the scroll with a little easing. Never the other way round. Don't touch the scroll position.
- Phones get their own shots where the desktop one crops badly. Expect that to be most of them.

## 2. Still Picture First

- Every beat has a still picture: a rendered frame of the real scene, exported by a script so you can redo them after a change.
- The first one's the opening view, served at a phone size and a wide size, and it's what the page shows while everything else loads.
- When the scene's ready it fades in over the still. If it never gets ready, nobody notices.
- Compile the shaders before the first visible frame, without blocking the page.
- Desktop starts the scene after the page has loaded and gone quiet. **Phones wait for the first touch or scroll.** On the reference site, the picture, the background compile and that wait together moved the phone Lighthouse performance score from 66 to 100.

## 3. Words Over Pictures

- Put a dark layer between the scene and the words, heaviest on the side the words are on. Start darker than you think.
- If the background's competing, darken the background. Don't add boxes, outlines or shadows to the text.
- Measure contrast against the brightest frame behind the words.
- Clear the stage before the next words arrive. Tie an object's exit to the end of its own section, not to a guess at the scroll distance.
- One big effect, right before the ask. Let people skip it, and play it once.
- Keep the subject on the other side of the screen from the text.

## 4. Drawing Real Numbers

If the scene shows a number, it shows *that* number. 36 dark windows out of 100. 1,200 houses at 1,000 projects each. Say the scale in the text beside it ("each house here is 1,000 of them"). If you can't draw it to scale, don't draw it.

## 5. Keeping It Fast

- One canvas. Repeat shapes with instancing, not copies.
- Do per-object animation on the graphics card, with a handful of shared values.
- Cap the pixel ratio (about 1.5 on phones, 1.75 on desktop).
- If frames come in slow, drop the resolution one step and check that it helped. If it didn't, put it back. The machine's busy and it isn't your fault.
- Draw nothing while a full picture or a plain section is covering the canvas.
- Skip the scroll and animation libraries. Sticky positioning and chapter lengths set in CSS do the job. Dropping them took build.wynter.ai's phone performance score from the 70s and 80s to 100.
- Seed the randomness, so the world's the same on every visit and in every screenshot.

## 6. Without 3D

These all get the still pictures and the complete text: no JavaScript, no WebGL, a lost graphics context, reduced motion, and a phone that hasn't been touched yet. Reduced motion switched on halfway through counts too.

**You can skip 3D altogether.** Set `scene: stills` and crossfade 5 to 12 good pictures with the same rules. It's cheaper, it's faster, and with a strong world it holds up fine.

## 7. Chapter Pictures

Every 2 or 3 beats, a full-screen illustration of a *person* in that world. The scene shows the idea, the picture shows who it happens to. Same colour rule, same night, text on the dark side.
