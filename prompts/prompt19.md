# Prompt 19 — Day 1, final 15-second video (storyboard retry, exact) — 15 Dec 2026

Storyboard: `prompts/day1-15-second-storyboard.md`, re-read from GitHub 15 Dec 2026, SHA 12e5aee1.
Follow the storyboard directions exactly. Nothing changed.

## The 15 seconds

Inside a car arriving at a Monument Valley overlook. Exactly 15 seconds.
Four spoken lines, locked voices, no narrator, no music.
New composition for each speaking turn; never a zoom-crop of the same picture.
Car rolls in, fully stopped by 3.6s. Red-rock view through the windows.

| Time | Speaker and voice | Exact line | Others |
|---|---|---|---|
| 0.0–3.6s | Luna — Paloma | "Look at those huge rocks! Wayne, were you napping?" | Wayne and Old Fish turn toward Luna. Luna looks toward Wayne. |
| 3.6–8.2s | Wayne — Miles | "I was not asleep. I was resting my one good eye." | Luna and Old Fish turn toward Wayne. Wayne looks back toward Luna. Only Wayne's mouth moves. |
| 8.2–11.8s | Old Fish — Caitlin | "I counted the bumps. My bowl needs a vacation!" | Luna and Wayne turn toward Old Fish. Only Old Fish's mouth moves. New wider composition showing the bowl and all three. |
| 11.8–15.0s | Luna — Paloma | "Let's count rocks instead: one, two, three!" | Wayne and Old Fish turn toward Luna. After the line, all three look out at the view. New view of the stopped car and red rocks. |

## Picture beats

- 0.0s car rolls into the overlook; Luna starts speaking, looks toward Wayne; Wayne and Fish look toward her; all eyes open.
- 1.8s Luna blinks once while speaking; Wayne and Fish keep looking toward her, mouths closed.
- 3.6s car stopped; Wayne starts his reply; Luna and Fish turn toward him; Luna and Wayne face each other.
- 6.0s Wayne blinks once while speaking, golden eye closes briefly; Luna and Fish keep looking toward him.
- 8.2s Old Fish begins, new wider composition; Luna and Wayne turn toward Fish.
- 10.0s Old Fish blinks once while speaking; Luna and Wayne keep looking toward the bowl, mouths closed.
- 11.8s Luna begins the counting line, new view; Wayne and Fish turn toward Luna.
- 13.5s Luna continues, eyes open; Wayne and Fish still face her.
- 15.0s line finished; all eyes open; all three look together toward the view.

Each character blinks once. Eyes reopen with the same shape, size and color.
Only the speaker's mouth moves; listeners blink and turn, mouths closed.

## Character preservation (from the storyboard)

- Luna: large round pale brown-grey eyes, smooth forehead fur, hanging ears with bright strawberry-red inner fur and simple white phoenix pattern, silver-grey fur, dark hematite pendant; no makeup, no smaller/almond eyes.
- Wayne: white chubby cat, exactly one brown eyepatch over his image-left eye, bright golden open eye, red scarf, gold back swirl.
- Old Fish: cute round silver-blue robot fish in a clear bowl, two large dark round eyes, exactly one tiny brass gear.
- No extra characters, objects, watermark or captions. No dialogue or speech bubbles drawn.

## Build method

Four clips, one per speaking turn, each generated from the approved Prompt 7 picture
(`day1-test/media-generation-d1-s02-prompt7-wayne-narrower-0-ce176ae9-27dc-4bcf-84dc-8ebf36795f4f.webp`)
with Luna's character pic as reference, trimmed to the storyboard timings
(3.6s + 4.6s + 3.6s + 3.2s = 15.0s) and joined. Voices synthesised with the locked
voices and placed at 0.0s, 3.6s, 8.2s and 11.8s. Note: the voice catalog has Paloma
and Miles exactly; it has no Caitlin, so Old Fish uses a distinct bright voice
(avocado_v2:rumi) and that substitution is reported to the user.

## Scoring

Score against the original Luna character pic. Rubric: Luna 30, Wayne body 25,
Wayne facial 15, temporal 15, style 10, costume 5. 90+ approve / 80–89 review /
below 80 regenerate. Frame-check eyes, ears, fur and blinks at 0.2s intervals.
