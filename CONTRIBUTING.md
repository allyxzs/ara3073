# Contributing to ARA 3073 — Myth Chronicler · Villains

Thanks for helping the chronicler keep better records. This project is deliberately small: one self-contained `index.html`, trilingual documentation, and a test script. Contributions that respect that shape are the easiest to merge.

## Ground rules

- **Local-first, always.** The agent must keep working as a single static file opened from disk, with no account, no server and no network calls. Do not add analytics, trackers, remote fonts or CDN dependencies.
- **Single file.** Runtime code lives in `index.html`. If a change needs a build step, it is probably the wrong change for this repository.
- **Villains stay fictional.** Chronicle invented villains, myths and lineages. Do not add content targeting real people.

## Before you open a pull request

1. Run the tests:

   ```sh
   node tests/run.mjs
   ```

   All checks must pass. If you change behaviour the tests cover, update the tests in the same pull request and explain why.

2. Open `index.html` locally and try the flow you changed in all three languages.

3. Keep commits small and descriptive; one concern per commit where practical.

## i18n parity (EN / PT-BR / ES)

- Every user-facing string must exist in English, Português (BR) and Español. No language may lag behind the others.
- `README.md`, `README.pt-BR.md` and `README.es.md` must stay in sync: same sections, same order, same facts.
- `docs/guide.md` is trilingual in one file; when you edit one language section, edit the other two in the same change.
- `examples/scenarios.md` keeps full scenarios in English with PT-BR and ES summaries; new scenarios need both summaries.
- Prefer natural phrasing over literal translation, but keep names, epithets and chronicle terms consistent across languages.

## Good contributions

- New chronicle lenses (trial record, heretical gospel, lighthouse log) that work in all three languages.
- Sharper contradiction, lineage and prophecy bookkeeping prompts.
- Accessibility fixes: keyboard flow, focus order, contrast, reduced motion.
- Documentation that makes the Myth Chronicler easier to use well.

## Please avoid

- Frameworks, bundlers or package dependencies for the runtime.
- Features that send seeds or chronicles anywhere off the device.
- Large rewrites without an issue first.

## Reporting issues

Open an issue with: what you did, the seed and language you used, what you expected, and what happened instead. Screenshots help; personal data does not — please do not paste private notes into issues.
