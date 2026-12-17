# 001 Memory profile: draft

## Goal

A local app that builds a personal memory profile: short-term span, and forgetting curves by channel and by material.

## Scope

- English UI and English material.
- Local only: Python stdlib server, vanilla JS, data in `data/` on the user's machine.
- Each learned item is tested exactly once, at 10 minutes, 1, 3, 7, 14 or 30 days. The real gap is recorded, so skipped days do not break a run.

## Measurements

### Short-term span

- Digits and words, forward, adaptive length.
- Presented by ear (speech synthesis) or by eye (one item at a time on screen).
- Output: longest reliable length per channel.

### Channels

- The same kind of item presented three ways: heard only, seen only, heard and seen.
- Test format is the same for all three, so only the learning channel differs.

### Material

- Concrete words, abstract words, number codes, pictures (simple generated shapes, tested by recognition), and short meaningful sentences.

### Curves

- Recall per delay with 95% intervals, a fitted power-law curve, and a half-life with its range.
- A difference is reported only when its interval excludes zero.

## Out of scope

- Learning style labels.
- Accounts, hosting, mobile app.
- Study plans and Anki export (phase 2).

## Open questions

1. Channels times materials times 6 delays is too many items for one person. Options: test channels on one material only, or cross only some cells. Which?
2. Test format for channel items: typed recall from a text cue, or recognition among 4 options? Typed recall is harder to guess but needs good spelling.
3. Native language: English words are harder for non-native speakers. Ship English only in v1, or a material pack per language from the start?
4. How long may one session be? The current estimate is 20 to 30 minutes on learning days.
5. Pictures: generated abstract shapes need no image licences, but are they a fair "visual" material?
