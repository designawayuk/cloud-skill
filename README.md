# Cloud Skill

Cloud Skill is the portable, evidence-informed well-being coaching kit used by [Pip](https://github.com/designawayuk/Pip). It contains concise system contracts, routable coaching methods, optional neurodiversity adaptations, and deeper maintainer references.

It is not therapy, clinical care, diagnosis, treatment, or crisis support.

## Use it in an AI chat

For a chat product that accepts custom instructions, copy `dist/pip-coach-complete.md` into its instruction or system-prompt field. The combined prompt includes every concise `SKILL.md` module but excludes the much larger maintainer references.

For an application with dynamic routing:

1. Read `manifest.json`.
2. Load every skill whose `activation` is `always`.
3. Select `routed` skills only when their `use_when` conditions match the conversation.
4. Enable `optional` skills only with the user's knowledge and consent.
5. Enforce `max_context_chars` when constructing prompts.
6. Treat `REFERENCE.md` files as maintainer material rather than automatic prompt content.

## Repository layout

```text
manifest.json
skills/
  system/
  core/
  optional/neurodiversity/
dist/pip-coach-complete.md
scripts/
```

## Build and validate

Requires Node.js 22 and a standard `tar` executable for release packaging.

```bash
npm run build
npm run check
npm run release
```

`npm run build` regenerates the manifest and combined prompt. `npm run check` fails if generated files are stale or skill metadata is invalid. `npm run release` creates the versioned `.tar.gz` asset and `SHA256SUMS` used by Pip's updater.

## Releases and compatibility

Stable semantic-versioned GitHub releases are the distribution contract. Applications should download the named `pip-coaching-kit-v<version>.tar.gz` asset, validate its GitHub digest and manifest checksums, and activate it atomically.

The manifest declares its schema version and minimum compatible Pip version. Breaking manifest changes require a new schema version and a major catalogue version.

## Licence

Original guidance is licensed under [CC BY 4.0](LICENSE). See [ATTRIBUTION.md](ATTRIBUTION.md) for reuse requirements and notes about third-party frameworks and assessments.
