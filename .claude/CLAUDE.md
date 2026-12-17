# dos2-skills

A Svelte app for looking up Divinity: Original Sin 2 skills by skill tree. It's
finished enough to use, and quiet. The companion app being built now is
p3r-companion, which takes its shape from this one.

## Read the code as the example

What's worth copying, and where it is:

- A data file imported `?raw`, checked by a schema, made into domain objects:
  `src/data/skills.yaml`, `src/js/skill/schema.js`, `Skill.fromYAML`
- State in a class with `$state`: `src/js/settings.svelte.js`
- One class per behaviour: `src/js/strategy.js` (filters), `src/js/sorting.js`
- Small components that take `$props()`: `src/components/`
- Styles in SCSS with named colours: `src/css/`
- Tests in a `test/` folder beside what they test, on vitest and happy-dom
- Tool configs in `.config/`

Where p3r-companion does one of these differently, p3r is the newer answer.

## Working here

Run everything through `make`, never `npm` directly: `make start` serves on
port 8000, and `make test` and `make lint` check. A merge to `main` deploys.
