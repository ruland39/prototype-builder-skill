# Contributing

Thanks for helping improve Prototype Builder.

## Ground rules

- Keep the skill domain neutral. Do not add brand, product or market specific content to `SKILL.md`. Put that in a separate domain skill.
- Keep `skills/prototype-builder` to a single `SKILL.md`. Do not add a README inside it.
- The frontmatter `description` decides when the skill triggers. Change it carefully and test the wording.
- Keep instructions explainable. Say why a rule exists, not only what it is.

## Proposing a change

1. Open an issue describing the problem, ideally with the Figma structure that caused it (no confidential designs).
2. Make the change in a branch and update `CHANGELOG.md`.
3. Test it on at least two different Figma files, one simple and one multi-screen.
4. Open a pull request with before and after notes.

## Packaging

From the repo root, zip the skill folder and rename it to `prototype-builder.skill`, then place it in `dist/` for releases.
