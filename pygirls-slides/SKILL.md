---
name: pygirls-slides
description: Build, edit and review PowerPoint (.pptx) decks for PyGirls, the volunteer program that teaches girls to code in Python, using the official PyGirls template, logos and robot mascots. Use this skill whenever the user asks for slides, a deck, a pitch, an onboarding or training presentation, a trainer or moderator guide, a partner or sponsor outreach deck, or any presentation for PyGirls or pygirls.io, or hands over a PyGirls .pptx to edit, extend or translate, even if they never say "PyGirls template" or name the file format.
license: Apache 2.0 (technical parts adapted from the built-in pptx skill; see LICENSE.txt)
---

# PyGirls slides

PyGirls is an all-volunteer program that teaches girls aged 12 to 19 to code in Python, free of charge, in weekly one-hour Zoom classes. Its decks are built on one official template with a distinctive look (gradients, robot mascots, Trebuchet MS). Recreating that look from code always looks off, so **every PyGirls deck is built by editing a copy of the bundled template**, and the logos and robots come from the bundled brand assets.

## Workflow

1. **Identify the deck type and audience** (table below). If the request doesn't make it obvious, ask one short question. The type decides the master, the structure and the tone.
2. **Read `references/brand.md`** for the template's layouts, colors, assets and the patterns the real decks follow.
3. **Read `references/pptx-engineering.md`**, section "Editing existing decks and templates", before touching any XML. Copy `assets/PyGirls_template.pptx` to the working directory first and never edit the bundled file in place.
4. **Plan the story as a list of slide titles** and check that the titles alone tell the argument. Then map each slide to a template layout or a template slide worth duplicating.
5. **Do all structural work first** (add, delete, reorder slides with `scripts/add_slide.py`, then `scripts/clean.py`), and only then edit text and place images.
6. **QA.** Content check with `scripts/slide_text.py`, file check with `scripts/office/validate.py <deck> --original assets/PyGirls_template.pptx`, then render every slide and look at it (the engineering reference says how). Fix overflow, overlaps and leftover template text before delivering.
7. **Deliver** the .pptx with a short note: what the deck argues, what is still a placeholder, what needs review.

## Deck types

| Type | Audience | Typical shape |
|---|---|---|
| Outreach | Corporate and social-impact partners, sponsors, parents | Context, what we do, how it works, impact numbers, voices, the offer, who is involved, partnerships, next steps, thank you, appendix |
| Onboarding | New volunteers | What is PyGirls, how classes work, who is involved and the roles, next steps, logistics, terminology |
| Role deep dive (trainer, moderator) | Volunteers in that role | Role overview, then numbered stages (before, during, after the lesson), activities, troubleshooting, next steps, key contacts |
| Parent or technical how-to (for example Zoom permissions, keyboard cheat sheets) | Parents and girls | Who is this for, why it is needed, what you need, steps by OS version, screenshots |

**Masters.** Build on the Purple master by default and intersperse Green layouts to change up the look and feel, for example on a divider, a callout slide or a section that deserves a different mood. Keep it deliberate: runs of two or three slides in one color, not alternating every slide. When editing an existing deck that is mostly Green (as the deep-dive decks are), keep its balance.

## Conventions

- **Language is English** unless the user asks for another.
- **File names** follow the pattern the real decks use: date, type, audience, language. Example: `20261124_OUTREACH_Corporate_EN.pptx`. Use `yyyymmdd` by default, or `yyyymm` for monthly training material if the user's existing files do. Use `_vNN` for working versions of onboarding material (`..._v02`). Language suffix `EN` unless told otherwise.
- **Placeholders** are written `<<< like this >>>` for anything the user still has to supply. They are easy to search for, so no deck goes out with a hole in it. List what remains in your final note.
- **Unverified content gets `[REVIEW]`** next to the claim, and a line in the speaker notes saying what to check. Strip the tag only when the user confirms.
- **Numbers** come from the user or from a deck they supplied. The impact figures in `references/brand.md` are current as of November 2026 and can be reused as they stand. **Freshness check:** impact figures should be refreshed every three to four months. When the source of a figure is more than three months old, ask the user once whether the numbers need updating before using them, and say which source and date you are relying on. Never invent a statistic.

## Content about girls and families

PyGirls works with minors, so slides about them need extra care. These are the defaults:

- **No photos in new decks.** Use only the graphic, cartoon images: the robot mascots, illustrations, icons and the template's own artwork. Don't add photographs of girls, parents or volunteers, and don't pull photos from the team-pictures or website folders. When editing an existing deck, leave its photos as they are and don't add new ones.
- **No names of participants or parents.** Don't write a girl's or parent's name, school or other identifying detail on a slide. When reusing a quote or journey from an existing deck, drop the attribution to a name and use a generic one ("a parent", "a PyGirl"). Don't put real names in alt text, notes or file properties either.
- Partner logos and names appear only for partners already shown on an existing slide, unless the user adds a partner.

## Voice

Warm, encouraging, plain language, a little playful, and concrete about the impact for girls and for partners. Spell out STEM and DE&I on first use. Titles are full sentences that state the point, with the key phrase set in the emphasis color, for example "PyGirls teaches girls to code in Python to spark their interest in STEM for free". Deep-dive slide titles use the pattern `Topic | takeaway`, for example "Breakout rooms | Crafting a frictionless experience".

## Don't

- Don't recreate the look in pptxgenjs or with generic colors and fonts.
- Don't redraw or approximate the robots or logo. Use the files in `assets/`, or duplicate template slides that already carry them.
- Don't put another organization's branding on a PyGirls slide, beyond partner logos where the deck calls for them.
- Don't ship leftover template text, empty placeholders or slides with overflowing text.
