# Skills

A private collection of custom [Agent Skills](https://docs.claude.com/en/docs/agents-and-tools/agent-skills/overview) for Claude. Each skill is a folder with a `SKILL.md` file (instructions and a short description that tells Claude when to use it) plus any supporting scripts, reference files and assets.

## Skills in this repo

| Skill | What it does |
|---|---|
| [`pygirls-slides`](pygirls-slides/) | Builds, edits and reviews PowerPoint decks for PyGirls using the official template, logos and robot mascots. Covers outreach, onboarding, role deep-dive and parent how-to decks. |
| `tbd next skill` | Planned. |

## Repository layout

```
skills/
├── README.md
├── .gitignore
└── pygirls-slides/
    ├── SKILL.md              # instructions and trigger description (required)
    ├── LICENSE.txt
    ├── references/           # brand guide and technical notes, loaded as needed
    ├── scripts/              # helpers for editing, cleaning, rendering and validating .pptx files
    └── assets/               # official template, logos and robot mascots
```

Each new skill gets its own top-level folder named after the skill, in lowercase with hyphens.

## Using a skill

**Claude Code**

Copy the skill folder into your personal skills directory (available in every project), or into a project's `.claude/skills/` folder (available only there):

```
cp -r pygirls-slides ~/.claude/skills/
```

**Claude.ai**

Zip the skill folder so that `SKILL.md` sits at the top level of the zip, then upload it in Claude's skills settings. Skills can also be shared as a `.skill` file, which is the same zip.

```
zip -r pygirls-slides.skill pygirls-slides -x "*.DS_Store" "*/__pycache__/*" "*/evals/*"
```

Start a new chat after installing. Claude loads a skill when your request matches its description, for example "make a PyGirls outreach deck for a partner". You can also ask for it by name.

## Updating a skill

1. Edit the files in the skill's folder. `SKILL.md` holds the rules, and `references/` holds the detail.
2. Test with real requests in a fresh chat. Look at the output, not just whether the skill triggered.
3. Commit with a message that says what changed and why, for example `pygirls-slides: default to Purple master, intersperse Green`.
4. Reinstall the updated skill wherever you use it.

## Conventions

- Keep `SKILL.md` short and put long material in `references/`.
- Put everything about when to use a skill in its `description`, because that is how Claude decides to load it.
- Use `<<< placeholders >>>` for anything a person still has to fill in, and `[REVIEW]` for content that has not been checked.
- Never commit secrets, access tokens or personal data.

## PyGirls content rules

The PyGirls skill works with material about minors. New decks use only the graphic, cartoon imagery (robots, illustrations, icons) and no photographs. They contain no names of participants or parents. Keep this in mind when adding examples, test files or screenshots to the repo.

## Access

This repository is private. Add collaborators under **Settings, then Collaborators**. Before making any part of it public, check that the brand assets, logos and template can be shared.

## License

Technical helper scripts in the PyGirls skill are adapted from the built-in pptx skill and are licensed under Apache 2.0 (see `pygirls-slides/LICENSE.txt`). PyGirls names, logos, robot mascots and the template are the property of PyGirls and are not covered by that license.
