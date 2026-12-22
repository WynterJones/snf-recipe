# ADR 06 — One Clock, Live Sound

## Status
Accepted (Core)

## Context
The simple way to make a film is to bake voice, music and effects into one file. Then a reader who scrolls at their own pace hears nothing, "voice only" needs its own timings, and changing the rain means mixing everything again.

## Decision
1. Voice and music go into two files of the same length: `full` and `voice`. One set of timings covers both.
2. Sound effects stay separate and fire live from what the page is doing.
3. In listen mode the audio's time decides where the page is. The page's position decides everything else, exactly like it does for a reader.
4. The voice and music play through a plain audio element. That keeps lock-screen controls and background playback simple. Only the effects go through the browser's audio engine.

## What's Out
- One big baked mix.
- Driving the camera straight from the audio clock. Two ways to move the camera means two sets of bugs.

## Consequences
- Rain starts when it's raining on screen, for everybody.
- Switching mixes keeps your place.
- An effect can land a few hundredths of a second late. For rain and thunder nobody cares. If a hit has to land on an exact beat of the music, put it in the music.
