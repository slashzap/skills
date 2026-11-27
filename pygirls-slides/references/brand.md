# PyGirls brand reference

## The template

`assets/PyGirls_template.pptx` is the official template (from the PyGirls Efficient Elements file). 16:9, 13.333 x 7.5 inches, font **Trebuchet MS** for headings and body (set in the theme, so text inherits it and should not name a font). It has two masters:

| Master | Theme | Layouts | Look |
|---|---|---|---|
| Purple (default) | "PyGirls Purple Grid 16:9" | 1 to 55 | Violet gradients, pale lilac panel `F3EAFD` |
| Green | "PyGirls Green Grid 16:9" | 56 to 111 | Green gradients, light gray panel `F2F2F2` |

Run `python scripts/thumbnail.py assets/PyGirls_template.pptx pygirls-thumbs` to see the sample slides: a title slide with the three robots, slice slides with the key message on a gradient side, a section header, and the closing "Thank you for your support" slide with the large robot.

### Theme colors

| | Purple theme | Green theme |
|---|---|---|
| Text 1 | `894AC1` | `575757` |
| Background 2 (panel) | `F3EAFD` | `F2F2F2` |
| Text 2 | `8B5CF6` | `3EAD92` |
| Accent 1 | `E32D91` pink | `03522D` deep green |
| Accent 2 | `C830CC` magenta | `197A56` green |
| Accent 3 | `EB96E2` light pink | `D4DF33` lime |
| Accent 4 | `30C1D7` cyan | `29BA74` bright green |
| Accent 5 | `8B5CF6` violet | `6E6F73` gray |
| Accent 6 | `28BA74` green | `295E7E` blue |

The brand style guide in the Brand Kit names a core palette that the real decks use for emphasis: dark green `0E3E1B`, teal `3CB296`, magenta `E627D3`, violet `6D27E6`, olive `A8B21C`. Emphasis text in the decks is mostly `E627D3` on light panels and `29BA74` for highlights. Prefer theme colors. Reach for a literal hex only when an existing slide already does.

### Fonts

The Brand Kit's style guide lists the Henderson family (a Boston Consulting Group typeface, copyright 2021), but the template and every example deck use Trebuchet MS. Use Trebuchet MS. Don't bundle or request the Henderson fonts. `[REVIEW]` Confirm Trebuchet MS is the intended font for all decks.

### Layouts (Purple master)

| Layout | Use it for |
|---|---|
| Title Slide, Title Slide alternate 1/2, Title Slide Workshops | Opening slide with robots and logo. Outreach and onboarding use alternate 1 |
| Title Only | Standard content slide |
| Gray slice heading, Section header box | Dividers and appendix openers |
| White one third, 1_ to 4_Green one third, Half, Green half, Green two third | Content slides with a gradient slice carrying the key message and the evidence on the light side |
| Arrow one third / half / two third (and Green and Left variants) | Directional or "from, to" messages |
| Big statement green, Big statement icon, Quote | One striking message or a testimonial |
| Picture Placeholder | Photo-led slides |
| End, End alternate 1 to 4, End Workshop | Closing slide with the large robot. Outreach uses End Workshop |
| Agenda variants, Disclaimer | Longer decks, legal text |

The Green master has the same set (layouts 56 to 111). The deep-dive decks use the Green title slide, a gray panel and a numbered corner badge at the top right of content slides.

To intersperse Green in a Purple deck, duplicate the Green counterpart of the layout you want (for example `python scripts/add_slide.py unpacked/ slideLayout60.xml` for the Green "Title Only"), or duplicate an existing Green slide. Pick the same-named layout from each master so the structure matches and only the mood changes. The picture, logo and footer come from the layout, so the two colors sit together cleanly.

## Assets (`assets/`)

| File | Use |
|---|---|
| `logos/logo-color-transparent.png` | Logo on light backgrounds |
| `logos/logo-black-transparent.png` | One-color black logo for print-like or mono slides |
| `logos/logo-white-green-i.png`, `logos/logo-white-transparent-i.png` | White logo on dark or gradient backgrounds |
| `robots/robot-pink.png`, `robot-green.png` (the mint "explaining" robot), `robot-yellow.png` | The three mascots, transparent PNGs. Use one or several for visual interest, never stretched or recolored |

The template's masters already carry the logo and footer, so only add a logo on a slide when a layout lacks one. A larger set exists in the user's graphic assets folder (more poses, badges, certificates, banners, Zoom backgrounds), so ask for a file if a deck needs one that isn't bundled.

## Patterns from the example decks

**Outreach** (`..._OUTREACH_Corporate_EN`)
- A small caps label above the title names the section: CONTEXT, WHAT WE DO ABOUT IT, HOW IT WORKS, METRICS, OUR OFFER, WHO IS INVOLVED, NEXT STEPS.
- Titles are statements, with the key phrase in the emphasis color.
- Big numbers as evidence (">3000 girls trained in Python") with a short label beneath, a one-line footnote giving definitions and source, speaker notes holding the narration.
- Contact slide ends with `team@pygirls.io` and `pygirls.io`.

**Onboarding** (`..._General_Onboarding_v02`)
- Reuses outreach slides (what PyGirls is, the numbers, roles) then adds how a class runs, the lesson demo, logistics ("A few words on logistics"), terminology, an example journey and the closing slide.
- Divider slides carry the question being answered ("What is PyGirls? What do the classes look like?").

**Role deep dives** (`..._Moderator_deep_dive`, `..._Trainer_deep_dive`)
- Opening role slide: "Moderators lead the introduction in the main room", with the role's responsibilities in a tinted box and a short list of the toolkit.
- Content slides are numbered by stage (1 before the lesson, 2 during, 2.a, 2.b, 2.c, 3 after) with the number in a corner badge.
- Titles use `Topic | takeaway`. Steps are numbered pink circles beside screenshots with callout boxes. An ACTIVITY tag marks hands-on exercises. A rounded note marks content that veterans can skip ("Not required for veteran moderators/trainers").
- Ends with Next steps and "Your key contacts", with a reminder to watch Slack.

**Parent how-to** (inside the trainer deck)
- "Who is this for?", "Why is it needed?", "Before you start, you will need...", then one slide per OS version with numbered steps and screenshots. Cheat sheets are tables of keys and combinations by operating system and keyboard layout.

## Audience facts the decks rely on

- Girls aged 12 to 19, one-hour weekly class on Zoom with about six girls per trainer, a curriculum built on games, a certificate on completing each level, nine levels, three sessions a year, all volunteer and free.
- Courses run in English, German, French and Spanish.
- Roles are grouped as "Frontline" (trainers, moderators, communications) and "Backoffice" (partnerships, participant recruitment, curriculum, volunteer ops, translation, tech stack, administration).
- Numbers in the outreach deck (more than 3,000 girls, more than 200 active volunteers, more than 100 volunteers running the program, more than 36 countries, 55 partners) are confirmed current as of November 2026. Reuse them with that date. After about three to four months, ask the user whether they need updating before using them again.
