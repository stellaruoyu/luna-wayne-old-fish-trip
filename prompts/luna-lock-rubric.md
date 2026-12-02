# Luna Lock — added to the rubric, 27 Nov 2026, updated 30 Nov 2026

User rule: **Do not touch a single bit of Luna from Prompt 5, and add that to the rubric.**

## The rule

Prompt 5's picture is Luna's frozen master for Scene S02:
`day1-test/media-generation-d1-s02-prompt5-luna-true-templ-0-1f07c192-3ead-4f30-935d-8efbb0341dcf.webp`
made from the uploaded Luna character pic
`workspace/user/media_library/image/LunaChracter.jpeg`.

In every future generation, Luna must stay exactly as she is in that Prompt 5 picture — same face, same eyes, same fur, same ears, same pendant, same scarf, same body, same pose. Do not redraw her, do not reinterpret her, do not "improve" her, do not change her at all.

The ONLY thing that may change about Luna is her lower mouth, moving in place a little while she talks. Nothing else. Not her eyes, not her cheeks, not her fur colour, not her ear shape, not her pendant.

## Update — 30 Nov 2026: Luna must stay alive, not a statue

User correction, 30 Nov 2026: **Luna looks like a statue when she is frozen completely. She should still blink and face Wayne, but no changing her eye style or color.**

So the Luna Lock is NOT "freeze Luna completely". It is:

- **Luna MAY blink.** A blink is a normal, brief eye close and reopen.
- **Luna MAY turn her head to face Wayne** while he speaks / while she listens to him.
- **After a blink, Luna's eyes must come back EXACTLY as before** — same style, same colour, same size, same shape:
  - large, soft, pale brown-grey jelly eyes
  - big white highlights
  - soft dark upper lash line only
  - NO thick black eyeliner, NO black lashes, NO pink-red iris, NO dark brown iris
  - NO smaller eyes, NO narrower / almond eyes after the blink
- **The same blink rule applies to Wayne.** Wayne's open eye must stay exactly as in the Prompt 7 picture after any blink:
  - round, bright golden-amber
  - same size, same shape, same colour
  - NO narrower almond yellow eye after a blink, NO eye shutting at the end of the clip
- **A fully frozen Luna is a fail, not a pass.** If Luna never blinks and never turns her head, she looks like a statue. Liveliness matters — blink and face Wayne — while identity must not change.

## Why it was added

Luna changed again in Prompt 6, even though Prompt 5 had her right: her eyes shut at 0s, went half-shut at 2.5s, and her face shifted, while Old Fish's frown was being fixed. Fixing Wayne or Old Fish must never change Luna.

## What went wrong in Prompt 12 — 30 Nov 2026 (do not repeat)

- A 0.5s frame check MISSED a blink at ~0.6s. Luna's eyes were large pale chibi brown-grey at 0–0.4s, she blinked shut at 0.6s, and after the blink her eyes came back smaller, darker brown, with thicker black lashes — not chibi any more — and stayed that way for the rest of the clip.
- Wayne did the same thing: his eye was round golden-amber at 0–0.6s, then after ~0.7s it redrawed to a narrower almond yellow eye, and shut at 4.8s.
- A post-generation fix that replaced Luna's whole body in every frame made her look like a statue — that is not the fix.
- A post-generation fix for Wayne's eye used the WRONG coordinates (it overlaid his forehead/ear, y 250–360 in a 1152x768 frame, not his eye at y ~376–440), so it did not fix his eye at all. Always verify the eye's real position in the frame before overlaying anything.

## Rubric change — automatic rejection

Added to the QC rubric in `CHARACTER-BIBLE-AND-IDENTITY-LOCK.md`, section 0 and section 7.

Any change to Luna from the Prompt 5 picture, in any frame, is an automatic fail, regardless of total score. That includes:
- eyes closing, half-closing, changing colour or shape
- **eyes changing style or colour AFTER a blink — Luna or Wayne (smaller, darker, thicker lashes, almond shape, yellow instead of golden-amber)**
- face widening or narrowing, cheeks enlarging
- fur going white, lavender, or dark
- ears changing colour or pattern
- pendant changing colour or shape
- pose changing
- **Luna fully frozen / statue-like: no blink, no head turn to face Wayne**

A clip that changes Luna cannot score 90+, cannot be accepted, and cannot be "corrected" by freezing her whole body — it must be regenerated with Luna locked, or the eyes only must be corrected to the exact Prompt 5 / Prompt 7 eyes.

This rule outranks every other rubric category. Luna lock first, then everything else.

## How to check it

- Check eyes at **0.2s intervals around every blink**, not just every 0.5s. A 0.5s check can miss a blink, and a blink redraws the eyes — they do not come back chibi on their own.
- Check both Luna's eyes AND Wayne's open eye after every blink, in every frame.

## How to apply it in every future prompt

Put this at the start of every video prompt, before any other instruction:

> LUNA LOCK — HIGHEST PRIORITY
> Do not touch a single bit of Luna from the Prompt 5 picture. Copy her exactly, pixel for pixel, in every frame. Only her lower mouth may move, in place, while she talks. If a requested movement would change Luna, do not do that movement.
>
> BLINK RULE — Luna MAY blink and MAY turn her head to face Wayne while he speaks. After any blink, her eyes must come back EXACTLY as in the Prompt 5 picture: large pale soft brown-grey jelly eyes, big white highlights, soft dark upper lash line, no thick black eyeliner, no dark brown iris, no smaller or almond eyes. Wayne's open eye must also come back EXACTLY as in the Prompt 7 picture after any blink: round bright golden-amber, same size and shape. Do NOT freeze Luna completely — a statue Luna fails.

## Update — 1 Dec 2026: ears, makeup, and eyes after a head turn (Prompt 14)

User correction, 1 Dec 2026: **Luna's ears turn different, she doesn't wear makeup, and the eyes changed AGAIN.**

Prompt 14 fixed Luna's forehead fur, but it did NOT fix her ears, makeup, or eyes. At 2.5s, after she turned her head to face Wayne:

- **EARS — automatic fail if they change.** Luna's inner ears must stay exactly as in the Prompt 5 / Prompt 7 picture: bright strawberry-red inside, with a simple white phoenix pattern. NO large orange phoenix bird drawn inside her ear, NO swirly orange pattern, NO floral lace, NO new ear illustration. The model inventing a big phoenix in her ear is a fail.
- **NO MAKEUP — Luna does not wear makeup.** NO pink eyeshadow, NO thick black eyeliner, NO mascara / long lashes, NO heavy pink blush patches, NO lipstick. Only the soft natural look in the template: a soft dark upper lash line and light rosy blush. Heavy eye makeup is a fail.
- **EYES — after a head turn, they must stay large, round, chibi eyes.** NO almond-shaped eyes, NO half-lidded / slanted eyes, NO smaller eyes after the turn. Eye colour alone is not enough — shape and size must also stay the same. In Prompt 14 her eyes went almond and half-lidded after the turn, even though the colour stayed pale brown-grey, and that is still a fail.

These three are added to the automatic-fail list: ears changing pattern, Luna wearing makeup, eyes changing shape/size after a head turn or a blink.
