# Phase 0 — Words & Evidence

> **Goal:** A plain HTML page that already makes the argument. No scene, no sound, no effects.

---

## Scope

1. **The beat sheet:** `story/beats.json`, valid against `spec/contracts/beats.schema.json`. The user reads it and says yes before you write copy.
2. **The page:** one HTML file, every beat in order, real headings, final words. Headline first, argument in the first screen.
3. **The evidence:** each number with its link and its caveat beside it. Open every link. Find the number on that page.
4. **The other side:** one section that says when the argument doesn't apply.
5. **One thing to do:** the last section gives them a single step they can take today.
6. **The basics:** title, description, share tags, structured data, real `404`, `robots.txt`, `sitemap.xml`, `llms.txt`, 2 fonts at most, readable on a phone.
7. **Page tests** that fail if a number loses its source link, a heading level gets skipped, or a banned word shows up.

Read the whole page out loud. Fix every place you trip.

---

## Exit Gate

- [ ] `AC-P0-01`: The beat sheet passes its schema, and every beat changes something in the world.
- [ ] `AC-P0-02`: Every number has a working source link beside it, and the page it opens says that number.
- [ ] `AC-P0-03`: Someone who hasn't seen it can say the argument back after one read.
- [ ] `AC-P0-04`: It reads well at `375×812` and `1440×900` with JavaScript off.

Set `phases.P0: passed` in `.recipe/lock.yaml`. If you stopped here you'd still have a good page.
