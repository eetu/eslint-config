# Changelog

Notable changes to @anarkisti/eslint-config. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and @anarkisti/eslint-config uses
[Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.1.1] - 2026-12-30

### Changed

- Import sorting (eslint-plugin-simple-import-sort 14) handles string literals as export
  names (`export { a as "a-b" }`); a file that uses them may need `eslint --fix` once.

### Fixed

- The README's install command pulled in TypeScript 7, which crashes ESLint. The command
  now asks for `typescript@6`.

## [1.1.0] - 2026-06-19

### Added

- `@anarkisti/eslint-config/web`: the Node preset plus browser globals, for plain JS/TS
  projects with no framework.

## [1.0.0] - 2026-06-10

### Added

- **First release:** ESLint flat configs for TypeScript projects, for ESLint 9 or later.
- `@anarkisti/eslint-config/node` (also the package's default export): ESLint's and
  typescript-eslint's recommended rules, sorted imports and exports, unused imports as
  errors, unused variables as warnings (`_` prefix ignored), Prettier compatibility.
- `@anarkisti/eslint-config/react`: the Node preset plus @eslint-react's recommended
  TypeScript rules and React Refresh's `only-export-components` (warn).
- `@anarkisti/eslint-config/svelte`: a function taking your `svelte.config.js`, giving the
  Node preset plus eslint-plugin-svelte's rules for Svelte 5 and SvelteKit.

[Unreleased]: https://github.com/eetu/eslint-config/compare/v1.1.1...HEAD
[1.1.1]: https://github.com/eetu/eslint-config/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/eetu/eslint-config/compare/v1.0.0...v1.1.0
[1.0.0]: https://github.com/eetu/eslint-config/releases/tag/v1.0.0
