# Contributing

## What lives here

This is a skill-only repo. The only files that matter:

| File | Purpose |
| :--- | :--- |
| `SKILL.md` | The Claude Code skill — behavior, prompts, step instructions |
| `references/*.md` | Reference docs the skill reads at runtime |
| `references/examples/*.design.md` | Example DESIGN.md files for few-shot generation |

## Source of truth

The `DESIGN.md` format, specification, linting rules, and CLI are defined and maintained by Google at [stitch.withgoogle.com/docs/design-md](https://stitch.withgoogle.com/docs/design-md/overview/). The reference files in this repo are derived from that documentation.

When Google updates the spec, the references here should be updated to match.

## Making changes

**To change skill behavior** (generation steps, linting instructions, export commands): edit `SKILL.md`.

**To update the spec or linting rules**: update the relevant file in `references/`. Cross-check against the upstream Google docs.

**To add an example**: add a valid `.design.md` file to `references/examples/`. Name it descriptively (e.g. `ecommerce-warm.design.md`). Run `npx @google/design.md lint` on it first — examples must be error-free. Good examples cover diverse styles (dark/light, dense/minimal, playful/serious) to improve few-shot generation quality.

## Testing

There is no automated test suite. To verify a skill change works:

1. Install the skill locally: `cp -r . ~/.claude/skills/generate-design-md`
2. Open Claude Code in any project
3. Run `/generate-design-md` and confirm the behavior matches your intent
4. Run `npx @google/design.md lint` on the generated output — should exit 0
