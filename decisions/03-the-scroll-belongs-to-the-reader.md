# ADR 03 — The Scroll Belongs to the Reader

## Status
Accepted (Core)

## Context
Two things want to take the wheel. Scroll effects want to pin sections and turn wheel ticks into animation frames. Listen mode wants to move the page along with the voice. Both make people feel like the page is broken.

## Decision
1. **Reading:** normal page scrolling, always. Tall sections give the scene room. The scene follows the scroll position and eases into place.
2. **Listening:** the page moves itself, because the reader asked it to by pressing play. The first wheel, touch, key or scrollbar drag ends that on the same frame.
3. When the reader takes over, **the voice doesn't stop**. They might be checking a source. One button goes back to the voice.
4. Nothing ever grabs the page back on its own.

## What's Out
- Pinned sections that hold the wheel, snapping, and smooth-scroll libraries that replace the browser's own.
- A timer that starts following again after a few idle seconds. It always fires while somebody's reading.

## Consequences
- You have to tell the page's own scrolling from the reader's. Listen for the *input* (wheel, touch, key, pointer on the scrollbar), not just the scroll event.
- `acceptance/fixtures/follow-rules.json` is the full list, and it's quick to test.
