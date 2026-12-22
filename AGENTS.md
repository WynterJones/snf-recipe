# Story Narrative Framework (SNF) — Open Recipe Agent Entry Point

You are reading an **Open Recipe**: a zero-code, agent-buildable spec for a **Story Narrative site**. That's one web page that makes one argument inside one world. The world changes as the reader scrolls, and the change *is* the argument. Read it at your own pace, or press play and the page performs itself: a voice reads the exact words on the page, each word lights up as it's spoken, and the scene, the music and the sound effects follow the same clock.

Your job is to **interview the user**, get their argument out of them, and **build their own site from scratch** in a folder they choose. Never inside this recipe repo, and never by copying the reference site's tower, houses, colours or words.

---

## Strict Order of Operations

Don't skip to the 3D. Everybody wants to skip to the 3D.

1. **Read these now:**
   - `IKIGAI.md`, `VERIFY.md`, `NEVER.md`
   - `spec/principles.md`
   - `spec/architecture.md`
   - `spec/story-model.md`
2. **Run the interview (`interview/protocol.md` + `interview/questions.yaml`):**
   - Detect what you can first. Ask **7 questions at most**.
   - Push back on a vague argument. If the user can't say it in one sentence, you're not ready for question 2.
   - Draft their `IKIGAI.md`, `VERIFY.md` and `NEVER.md` from this repo's and let them edit. If their verdict is `"Don't do this project."`, stop there and scaffold nothing.
   - Recommend one profile from `profiles/`.
3. **Set up the user's own repo:** their intent stack, `.recipe/lock.yaml` (validated against `interview/profile.schema.json`), `.recipe/decisions.md`, and `story/beats.json` (validated against `spec/contracts/beats.schema.json`).
4. **Build in order, passing each gate before the next:**
   - `phases/P0-words-and-evidence.md`: a plain page that already makes the argument.
   - `phases/P1-world-and-scroll.md`: the scene, tied to the scroll. Read `spec/scene.md` first.
   - `phases/P2-listen-mode.md`: voice, word timings, player. Read `spec/listen-mode.md` first. Skipped on profile 01.
   - `phases/P3-optional-modules.md`: only what's in the lockfile.
   - `phases/P4-proof-and-ship.md`: measured on the live site.
5. **Check every gate** against `acceptance/scenarios.yaml`, `acceptance/fixtures/` and the user's `VERIFY.md`.

---

## Non-Negotiable Rules

1. **The page works as plain HTML first.** Every word, number and source is real text in the document. The scene, the charts, the voice and the effects are decoration on top (`spec/principles.md`).
2. **One argument, one world, one colour rule** (`decisions/01`, `decisions/02`). Each colour in the scene has one meaning, written down, and it's used for nothing else.
3. **Evidence sits beside the claim** (`decisions/07`). No number ships without a source link next to it that you opened and read. You never invent a statistic, a quote or a customer. If a source can't be confirmed, cut the claim and tell the user.
4. **The scroll belongs to the reader** (`decisions/03`). Normal page scrolling. In listen mode the page may move itself, and it lets go on the first wheel, touch, key or scrollbar drag. Follow every row of `acceptance/fixtures/follow-rules.json`.
5. **Still picture first** (`decisions/04`). The first view is an image and text. The 3D loads after that, and on phones only after the first touch or scroll.
6. **The page is the script** (`decisions/05`). The recording reads the printed words in order. One automatic check compares the two, and a mismatch blocks the release.
7. **Nothing loads or plays until asked.** Zero audio bytes, zero player code and zero map code before the visitor reaches for Listen or a sound switch.
8. **Ask before spending money.** Voice, music and images can cost real money. Show the estimate, get a yes, write every paid request to a ledger, and stop at the cap in `lock.yaml`. Keys live in the environment, never in the repo.
9. **Public-domain sounds only, credited anyway** (`decisions/08`).
10. **Honest proof.** Never tick a `VERIFY.md` box from reading code. Record every deliberate deviation in `.recipe/decisions.md`.

---

## Work in Parallel Where It's Safe

Once P0 passes, the words are fixed, and these jobs don't touch each other: the scene, the still pictures, the sound picks, the music plan and the share images. Run them side by side if you can. The recording waits until the words stop changing, because every edit after that is a paid retake.
