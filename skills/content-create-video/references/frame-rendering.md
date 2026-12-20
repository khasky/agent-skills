# Frame rendering - engine, the one rule, capture, encoding, checks

This skill ships no program. The agent writes the page and the capture loop on this machine, in the session's temporary area; only the page and its assets go into `source/`.

## Which engine

| Situation | Engine |
| --- | --- |
| Nothing set up, one film wanted | A plain page with one clock function, with or without an animation library such as GSAP held on a paused timeline. The default: nothing to install in the project, and any browser opens the source |
| The project, or the user, already works with HyperFrames | HyperFrames: HTML compositions, its own linter, checker and renderer. Read the installed version's own skills or docs for the format |
| A React codebase, many films from one template, or the user names it | Remotion. Every value derives from the current frame; CSS transitions and animations do not render in it. Its license is free for individuals and small companies only, so say that before building on it |

What is already installed wins over what is nicer. Read the installed version's documentation before using an API, because all three change between releases. Adding an engine to the user's project is a new dependency and is asked about first; an isolated temporary folder is not.

## The one rule

**A frame depends on its time and on nothing else.** The page exposes one function that takes seconds and draws that moment completely, synchronously, from any previous state. Everything follows from it:

- No timers, no wall clock, no animation-frame loop, no CSS transition or CSS animation doing work the function does not control.
- No step that assumes the one before it ran. Text being typed is the first *n* characters of the string, with *n* computed from time; a counter is computed, not incremented.
- Randomness comes from a seeded generator and is drawn once, before the first frame.
- Layout is measured once, after the fonts are ready, and never during a frame.
- Each property of an element has one owner. Two animations writing the same transform fight, and the winner depends on the order of seeking.
- With an animation library, start and end values are both stated, because a start value read from the page is whatever the last seek left there.
- Embedded video or canvas is sought to the same time and waited for, or it is left out.
- A 3D scene sets every position, turn, size, visibility and label from the time, draws once, and only then returns. The drawing buffer is kept, so the capture does not photograph an empty canvas. No physics engine: falls and bounces are curves of time.

For preview, a small loop may call the same function from a real clock. It is off during capture, and no play button, scrubber or timecode is part of the frame.

## Capture

- The window is the frame's exact size at a device scale of 1. Both shapes come from one page with a switch for the layout, so the beats and the clock stay shared.
- Wait for fonts and images, draw time zero, and only then start.
- For frame *i*, draw time *i* divided by the frame rate, and take the picture after the drawing is done. The index is the source of the time; adding a rounded step drifts.
- 30 frames a second is enough for type and diagrams. Use 60 only for fast travel across the whole frame.
- Send the pictures straight into the encoder, so hundreds of files do not pile up on the disk. A nearly lossless JPEG is faster to take than PNG and is invisible after encoding; text on flat color at low JPEG quality is not.
- A long film is split into ranges rendered by a few browser pages side by side, which the one rule makes safe. Two to four pages on an ordinary machine, with the pieces joined in order.
- Time the first thirty frames and multiply. The user hears the estimate when it is more than a couple of minutes.

A draft at half size and half the frame rate finds nearly every problem for a fraction of the wait.

## Encoding

H.264 in MP4, 4:2:0 chroma with 8-bit color, constant frame rate, quality-based rate control around CRF 16 to 18, the index moved to the front of the file so playback starts before the download ends. Width and height are even. The color range and matrix are converted and tagged as BT.709; skipping that, or letting a fast low-precision converter do it, shifts the accent color. Read one flat-color pixel back from the MP4 and compare it with the value in the page: more than two steps out of 255 on any channel is a conversion fault, not compression. Thin colored lines on a saturated ground lose sharpness in 4:2:0, so make them thicker or closer to neutral.

With no sound, the file has no audio stream, unless a target platform is known to refuse such a file; then the stream is silent, and the report says so.

## Checks on the page

- Draw a time, draw a much later one, return to the first: both pictures of the first are identical. A graphics card may differ from itself in scattered pixels: draw the same second twice in a row to learn its noise, and accept no more than that. On a flat page the two match byte for byte. Do this for one moment in every beat. It catches nearly every broken film before the render.
- At the fullest moment of each beat, measure as for a still: boxes inside the frame, no overlapping texts, type above the floor, every glyph present.
- For each line, the time between landing and leaving is at least its reading time.

## Checks on the file

- Read size, rate, frame count, duration, codec, pixel format and streams from the MP4.
- Make a contact sheet of evenly spaced frames from the MP4, and open it.
- Open the frames just before, at and after each join. A flash, an empty stage or a jump lives in one or two frames, and the contact sheet misses it.
- Run a detector for frozen and for black stretches. Each one found is either in the storyboard or a fault.
- Look at the beat frames at 360 pixels wide, and at the first frame by itself, as the poster.
- In the tall film, lay the covered zones over the beat frames and confirm nothing to read is under them.

What was looked at is stills. Say that the motion was judged from frames, and that nobody has watched the film at speed, unless somebody has.
