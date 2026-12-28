# Changelog

All notable changes to this project will be documented in this file.

## 0.2.0 - 2026-12-28

### Changed
- Upgrade runtime dependencies: `commander` `^14.0.3`, `glob` `^15.0.17`, and `ts-morph` `^29.1.1` (resolving all 4 `npm audit` vulnerabilities, including critical `cross-spawn` and high `brace-expansion`).
- Upgrade dev dependencies: `typescript` `^6.0.3` and `@types/node` `^20.19.43`.
- Switch `tsconfig.json` to `"module": "NodeNext"`, `"moduleResolution": "NodeNext"`, and explicit `"types": ["node"]` for TypeScript 6 compatibility.
- Use the preferred `globSync` named import from `glob` in `src/generator.ts`.
- Set minimum runtime requirement in `package.json`: `"engines": { "node": ">=20" }`.

## 0.1.4 - 2026-05-04

### Documentation
- Expand npm `description`, add `author`, and extra `keywords` for registry SEO.
- Add FAQ, GitHub About/topic suggestions, and a maintainer 7-day SEO checklist to the README.

## 0.1.3 - 2026-05-04

### Documentation
- Add README Support section with maintainer contact email for configuration or runtime issues.

## 0.1.1 - 2026-04-23

### Fixed
- Add a Node.js shebang to the CLI entrypoint so `npx nest-testgen ...` runs correctly on Windows instead of prompting to open `index.js`.

### Changed
- Rename package to `@waqas385/nestjs-testgen` and update CLI examples/usages accordingly.
