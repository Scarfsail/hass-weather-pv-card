# Agent Instructions

## Conventions

- Commits follow the Angular convention. semantic-release publishes from `main`: `feat` is a minor release, `fix`, `perf` and `chore(deps)` are patches.
- Build with `npm run build-dev` or `npm run build-prod`. There is no `npm run build`.
- Import from `lit`, not `lit-element`.
- In components, put `static styles` before the properties, and private helpers after `render()`.
