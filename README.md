<div align="center">

# Story Narrative Framework (SNF)

### **Turn one argument into a website people read to the end, or press play and watch.**

*An [Open Recipe](https://openrecipe.wynter.ai). Not open source. Zero lines of app code. Point your AI coding agent at this repo: it interviews you about your argument, your world and your evidence, and builds your own story site from scratch.*

[![Open Recipe](https://img.shields.io/badge/Open_Recipe-v1.2.0-d0184a?style=flat-square)](./SPEC_VERSION)
[![App Code](https://img.shields.io/badge/App_Code-0_Lines-0c0c0f?style=flat-square)](./OPEN_RECIPE.md)
[![Modules](https://img.shields.io/badge/Modules-Sound_%C2%B7_Cards_%C2%B7_Charts_%C2%B7_Share_%C2%B7_Keepsake-2a5fd0?style=flat-square)](#optional-modules)
[![License: MIT](https://img.shields.io/badge/License-MIT-71717a?style=flat-square)](./LICENSE)

<br />

<img src="./assets/wireframe.svg" alt="Concept wireframe. A browser window shows a night scene with a tall blue tower and one small red house, a headline on the left with one word lit up, and a player bar along the bottom. Below it, four tracks line up under one playhead: the page, the voice, the score and the sound." width="100%" />

<sub><em>One page, one clock. The scene here is the reference site's. Yours will be your own.</em></sub>

</div>

---

## See One First

**[singletenantsoftware.com](https://singletenantsoftware.com)** is the reference. It argues you can own the small software you're renting, and it shows it with a blue tower, a red house and one long night. Scroll it, then press Listen.

**[build.wynter.ai](https://build.wynter.ai)** is a second one with different choices: a longer product story, told in chapters, with no voice.

---

## Start in 10 Seconds

Clone this and point **Claude Code**, **Codex**, **Antigravity**, **Cursor** or **OpenCode** at it:

```bash
git clone https://github.com/WynterJones/snf-recipe.git
cd snf-recipe
```

Then give your agent one prompt:

```text
Read AGENTS.md and interview me to build my own Story Narrative site.
```

Your agent will:
1. **Ask what you're arguing.** One sentence somebody could disagree with. This is the hard part, and it'll push back if you're vague.
2. **Help you find the world.** One place where people can watch that argument happen, and two colours that each mean something.
3. **Check your evidence.** A real source beside every number, or the number goes.
4. **Build it words first.** Then the scene, then the voice. You can stop after any phase and still have something finished.

> **You don't need to know 3D, audio or animation.** You need an argument and an opinion about how it should feel.

---

## What You're Making

- **It's a normal web page.** Real text, real links. Search engines and screen readers get all of it.
- **The world changes as you scroll, and the change is the argument** ([ADR 01](./decisions/01-one-argument-one-world.md)).
- **Colour means something.** On the reference site blue is rented and red is owned, everywhere, including the charts ([ADR 02](./decisions/02-colour-carries-meaning.md)).
- **Press Listen and it plays.** A voice reads the words that are printed there, each word lights up, and the page moves along with it. Touch the wheel and it's yours again ([ADR 03](./decisions/03-the-scroll-belongs-to-the-reader.md), [ADR 05](./decisions/05-the-page-is-the-script.md)).
- **It's quick.** A picture shows first. The 3D, the player and the sound all wait their turn ([ADR 04](./decisions/04-still-picture-first.md)).
- **It's honest.** Sources beside the claims, bets labelled as bets, and one section on when you're wrong ([ADR 07](./decisions/07-evidence-beside-the-claim.md)).

---

## Pick a Size

| Profile | Best for | Includes | Paid services |
|---|---|---|---|
| **[`01-read-only`](./profiles/01-read-only.yaml)** | Your first one | The page, the evidence, the world that moves with the scroll | None |
| **[`02-read-and-listen`](./profiles/02-read-and-listen.yaml)** *(Recommended)* | Most people | Everything above + voice, music, lit-up words, a page that follows, a share kit | Voice and music, or do them yourself |
| **[`03-full-film`](./profiles/03-full-film.yaml)** | When you want to go all in | Everything above + live sound, chapter cards, charts drawn to scale, something for the reader to make | Voice, music, maybe illustrations |

### What it costs

The page, the scene, the sound effects and the hosting can all be free. **Voice and music are the paid parts.** The reference site uses ElevenLabs for both, and nothing here depends on it. Any service that gives you audio and a start time for each word will do, and so will your own voice and a microphone.

Finish the words before you record. A 1,000-word script is about 6,000 characters, which most services read for very little. It's re-recording the same scene nine times that adds up. Your agent has to show you an estimate, get a yes and stop at the cap you set.

### What you can skip

- **3D.** Crossfade 8 good pictures instead. Same rules, less work.
- **Music.** Voice and rain is a good film.
- **All the modules.** They're extras.

You can't skip the argument or the sources. That's basically the whole thing.

---

## Optional Modules

| Module | What it adds |
|---|---|
| [`live-sound`](./modules/live-sound/SPEC.md) | Rain, birds, switches and doors that follow the scene, for readers and listeners. Public-domain recordings, credited |
| [`chapter-cards`](./modules/chapter-cards/SPEC.md) | A few seconds of full-screen title between chapters in listen mode |
| [`true-to-scale-charts`](./modules/true-to-scale-charts/SPEC.md) | Numbers drawn as things from your world, counted out for real |
| [`share-kit`](./modules/share-kit/SPEC.md) | Copy link, written posts, pictures in three sizes and a small press kit |
| [`reader-keepsake`](./modules/reader-keepsake/SPEC.md) | One small thing the reader makes and takes with them |
| [`pop-ins`](./modules/pop-ins/SPEC.md) | Cutout pictures in mixed styles that arrive on their word, and a thread pinned to every headline |

---

## The Build, in 5 Slices

1. **[Phase 0 — Words & Evidence](./phases/P0-words-and-evidence.md):** a plain page that already makes the argument.
2. **[Phase 1 — World & Scroll](./phases/P1-world-and-scroll.md):** the scene, the camera, the fallbacks.
3. **[Phase 2 — Listen Mode](./phases/P2-listen-mode.md):** voice, word timings, score, player.
4. **[Phase 3 — Optional Modules](./phases/P3-optional-modules.md):** only the ones you picked.
5. **[Phase 4 — Proof & Ship](./phases/P4-proof-and-ship.md):** measured on the live site and on a real phone.

<details>
<summary><strong>Repository Map</strong></summary>

```text
snf-recipe/
├── README.md                          # You're here
├── IKIGAI.md  VERIFY.md  NEVER.md     # Why, proof, refusals
├── AGENTS.md                          # Agent entry point & hard rules
├── CLAUDE.md / GEMINI.md              # 1-line pointers to AGENTS.md
├── OPEN_RECIPE.md                     # What an Open Recipe is
├── SPEC_VERSION  LICENSE
├── assets/wireframe.svg
├── interview/                         # 7 questions, the protocol, the lockfile schema
├── profiles/                          # Read Only, Read + Listen, Full Film
├── spec/
│   ├── principles.md                  # 7 tenets and the 12 layers
│   ├── architecture.md                # What ships, when it loads, the one clock
│   ├── story-model.md                 # Argument, world, beats, words, evidence
│   ├── scene.md                       # Scroll to camera, stills, speed
│   ├── listen-mode.md                 # Recording, mixing, lit words, following
│   ├── lifecycle.md                   # Order of work, cost, changing it later
│   └── contracts/                     # Beat sheet, cues and sound-credit schemas
├── decisions/                         # 8 ADRs
├── phases/                            # 5 slices with exit gates
├── modules/                           # 5 opt-in specs
└── acceptance/                        # Scenarios and fixtures
```

</details>

---

## License

MIT. Use the method for anything. The site your agent builds is yours. Bring your own world though. The tower's taken.

---

<div align="center">
<sub>An <a href="https://openrecipe.wynter.ai">Open Recipe</a> distilled from <a href="https://singletenantsoftware.com">singletenantsoftware.com</a> by <a href="https://wynter.ai">Wynter Jones</a>.</sub>
</div>
