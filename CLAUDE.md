# threed — context for AI assistants

Agent skill for 3D creation. `SKILL.md` is the router/contract; depth lives in `references/` (craft, blender, cad, formats, generative, printing, recipes); `exports/threed.mdc` is the Cursor export; `evals/evals.json` holds eval cases.

## Working rules

- English first in docs; keep the Portuguese version (`README.pt-BR.md`) in sync at summary level.
- No secrets in the repo — no keys, tokens, codes or personal data, in code, docs or examples.
- Verify before claiming: check relative links resolve and read the diff before pushing.
- Commit messages in English, conventional commits, one logical change per commit.

## Design rules

- No generic purple/blue gradients; solid colors with real contrast.
- No bland default fonts; display type with personality.
- No centered hero with a generic title; asymmetric, left-aligned layout.
- No emoji as icons; simple shapes, lines or SVG only.
- No identical cards in a row; vary sizes and spacing.

- Do not break `SKILL.md` frontmatter: keep `name` stable and `description` within the 1024-character spec limit; move detail into the body or `references/`.
- Attribution is load-bearing: merged upstream material keeps its own license — keep `ATTRIBUTION.md` and inline credits accurate, and do not relicense third-party content.
