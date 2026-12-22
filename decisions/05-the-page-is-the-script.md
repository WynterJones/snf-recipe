# ADR 05 — The Page Is the Script

## Status
Accepted (Core)

## Context
The usual way to add audio is to write a separate voiceover. Now there are two versions of the story, and they start drifting the first time somebody fixes a typo. You also can't light up words that aren't there.

## Decision
1. The voice reads the words printed on the page, in page order.
2. Narrated elements are marked in the HTML. The recorder reads the HTML file itself, so there's no second copy of the script.
3. Every printed word gets one start time. A pronunciation list handles words that are said differently.
4. An automatic check compares the page with the recording before every release.
5. Notes, tables and sources stay silent. Reading a footnote out loud kills the pace.

## The One Exception
Chapter cards can have their own spoken line. The card shows that line while it's said.

## Consequences
- The writing has to work out loud. That makes the reading version better too.
- Editing copy after recording costs a retake. Freeze the words first.
- Accessibility comes along for free: anyone can follow by ear, by eye or both.
