# Interview Protocol

The interview has two jobs: **get the user's own argument out of their head** and **write a clean `.recipe/lock.yaml`, `.recipe/decisions.md` and `story/beats.json` in their new project folder**.

Most of the site's quality is decided here. Keep it short, but don't accept mush.

---

## Step 1 — Detect First (Zero Questions)

If you can run commands, check quietly:

- **OS & arch:** `uname -sm`
- **Tools:** `node -v`, `bun -v`, `python3 --version`, `ffmpeg -version`
- **Workspace root:** does `~/Work`, `~/Projects`, `~/Code` or `~/dev` exist?
- **Keys already in the environment:** look only for the *names* of speech or image service keys. Never print a value.
- **Anything they've already written:** a post, a talk, a doc on the subject. Ask if you can read it.

Show a 3-line summary.

---

## Step 2 — The Story (Questions 1 to 4)

Ask `argument` first, on its own. Wait. Everything depends on it.

Push back when you hear:

- **A topic instead of an argument.** "It's about remote work." What about it? What would someone who disagrees say?
- **An ad.** Would they still believe it if they had nothing to sell?
- **An "and".** That's two sites. Pick one.
- **Everybody.** Who exactly? What do they believe today?

Then `world`, `colour_rule` and `evidence` together. For the world, offer **three** ideas of your own based on their argument, each with its first frame and last frame, and ask which one they can already see. Don't offer the reference site's tower and houses.

For evidence, ask what they already have. If a number has no source, look for one together. If there isn't one, it goes on the page as their opinion or not at all.

---

## Step 3 — The Build (Questions 5 to 7)

Ask `profile`, `voice` and `project` in one message with your recommended answers filled in, so they can reply "defaults".

- Recommend `01-read-only` if the words aren't finished, there's no budget, or they've never made one of these.
- Recommend `02-read-and-listen` for most people.
- Recommend `03-full-film` only when they've got the time and they want the effects, the cards and the share kit too.

You can always move up a profile later. Nothing gets thrown away.

---

## Step 4 — Confirm the Intent Stack

Draft their own `IKIGAI.md`, `VERIFY.md` and `NEVER.md` from this repo's. One-sentence `Reason`, no `"and"`. Swap the three-line aesthetic anchor for their world. If the honest verdict is `"Don't do this project."`, say so and stop.

---

## Step 5 — Show the Plan

One screen:

- The argument, the world and the colour rule, one line each
- The beat list: number, change, shot
- The evidence that's confirmed, and the claims you cut
- Profile, modules, and what's being skipped
- What it'll cost, with the cap
- What Phase 0 proves first

Wait for "looks good" before you write a line of code.

---

## Step 6 — Set Up Their Repo

In the **user's folder**, never this one:

1. `git init -b main` with a `.gitignore` covering `.env*`, `node_modules/`, build output and `audio/work/`.
2. Their three intent files at the root.
3. `.recipe/lock.yaml`, valid against `interview/profile.schema.json`.
4. `.recipe/decisions.md` with their answers, the claims that got cut and why, and any deviation from this recipe.
5. `story/beats.json`, valid against `spec/contracts/beats.schema.json`.
6. Go to `phases/P0-words-and-evidence.md`.
