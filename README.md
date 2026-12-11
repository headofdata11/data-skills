# data-standards

Reusable standards for creating clean data at the source, packaged as Claude skills.

Analytics teams spend a lot of time decoding raw tables with cryptic names and unclear types. When a company builds its own software in-house, it can design the data properly from the start. These standards make that easier.

## Skills

| Skill | What it does |
|-------|--------------|
| [data-naming-conventions](skills/data-naming-conventions/SKILL.md) | Helps Claude design and review tables with clear names, predictable types and safe schema changes |

Not using Claude? The [full conventions](skills/data-naming-conventions/references/naming-conventions.md) and the [templates](skills/data-naming-conventions/templates) work on their own.

## Install

For Claude Code, on macOS or Linux:

```bash
git clone https://github.com/headofdata11/data-standards.git
mkdir -p ~/.claude/skills
cp -R data-standards/skills/data-naming-conventions ~/.claude/skills/
```

Start a new Claude Code session, then ask something like:

> Design the tables for our order system using the data naming conventions.

> Review this CREATE TABLE statement against the data naming conventions.

## Guidance, not enforcement

These skills are proposals. Claude will usually follow them, but there is no guarantee. For anything business-critical, add automated checks to your pull requests and make them required, so a bad change can't be merged. See [what to check](skills/data-naming-conventions/references/naming-conventions.md#8-guidance-is-not-enforcement).

## License

[MIT](LICENSE)
