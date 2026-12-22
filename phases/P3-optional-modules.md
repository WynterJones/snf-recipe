# Phase 3 — Optional Modules

> **Goal:** Build only what's in `modules[]` in `.recipe/lock.yaml`. One at a time, each one finished before the next.

---

## Order

1. **`true-to-scale-charts`** -> [`SPEC.md`](../modules/true-to-scale-charts/SPEC.md): numbers drawn as things from your world.
2. **`live-sound`** -> [`SPEC.md`](../modules/live-sound/SPEC.md): rain, birds and switches that follow the scene.
3. **`chapter-cards`** -> [`SPEC.md`](../modules/chapter-cards/SPEC.md): a full-screen title between chapters, in listen mode. Needs P2.
4. **`share-kit`** -> [`SPEC.md`](../modules/share-kit/SPEC.md): link, posts, pictures and a small press kit.
5. **`reader-keepsake`** -> [`SPEC.md`](../modules/reader-keepsake/SPEC.md): something small they make and take with them.
6. **`pop-ins`** -> [`SPEC.md`](../modules/pop-ins/SPEC.md): cutouts that arrive on their word, and a thread pinned to every headline. Last, because it has to fit around everything else.

After each one, scroll the whole page again and check it's still about the argument. If a module's more interesting than the story, turn it down.

---

## Exit Gate

- [ ] Every enabled module passes its `AC-MOD-*` scenario.
- [ ] The first-load size and the P1 frame times haven't moved.
- [ ] Set `phases.P3: passed`, or `skipped` if there weren't any.
