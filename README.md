# capta-config

Shared config for **public Capta projects** — the libs and apps you share with others (open-source style): **Biome** (lint + format), **TypeScript** base configs, and optional **EditorConfig**. Use it in capta-planner, capta-tools packages, Copylume, or any repo that should stay consistent. **capta-core** (the company private platform) can use this too; the package itself is public and reusable by anyone.

## What’s in the package

| Export | Purpose |
|--------|--------|
| **Biome** (`biome.json`) | Lint + format: line width 80, organize imports, noUnusedImports/Vars, noConsole allow list, ignores for .next, node_modules, __generated__, .vercel, .clerk, etc. |
| **tsconfig/base.json** | Base compiler options: ES2022, strict, noUncheckedIndexedAccess, Bundler resolution, isolatedModules. Use for libraries or as base for app configs. |
| **tsconfig/next.json** | Next.js app: extends base, adds allowJs, noEmit, jsx, incremental, Next plugin. Each app adds its own `paths`, `include`, `exclude`. |
| **.editorconfig** | Optional: indent (tab), EOL (lf), trim trailing, final newline. Copy to your project root; editors pick it up. |

## Setup

In any project that uses this config (your app, a capta-tools package, or a clone of capta-planner / Copylume):

1. Add the dependency:
   - **Published (when available):** `"capta-config": "^0.1.0"`
   - **Local / monorepo sibling:** `"capta-config": "file:../capta-config"` (adjust the path to where the capta-config repo lives).
2. Run `pnpm install`.

### Biome

In the project root, create or replace `biome.json`:

```json
{
	"$schema": "https://biomejs.dev/schemas/1.9.4/schema.json",
	"extends": ["capta-config"]
}
```

Use `biome check .` and `biome check --write .` for lint and format.

### TypeScript (Next.js app)

In the app root, create or extend `tsconfig.json`:

```json
{
	"extends": "capta-config/tsconfig/next.json",
	"compilerOptions": {
		"paths": { "@/*": ["./*"] }
	},
	"include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", ".next/types/**/*.ts", ".next/dev/types/**/*.ts"],
	"exclude": ["node_modules"]
}
```

Adjust `paths`, `include`, and `exclude` per app (e.g. `@/*: ["./src/*"]` for `src/` layout).

### TypeScript (library / package)

For a package (no Next.js), extend the base:

```json
{
	"extends": "capta-config/tsconfig/base.json",
	"compilerOptions": { "types": ["node"] },
	"include": ["src"]
}
```

### EditorConfig (optional)

Copy `.editorconfig` from this package into your project root so editors use the same indent, EOL, and trim settings. There is no “extends” for EditorConfig; copying is the usual approach.

## Overrides

- **Biome:** Add project-specific rules in your `biome.json` after `extends`.
- **TypeScript:** Override or add `compilerOptions`, `include`, `exclude` in your `tsconfig.json` as needed.

## Who it’s for

- **Public / shared projects** — capta-planner, capta-tools packages, Copylume: libs and apps meant to be reused, forked, or learned from (open-source friendly).
- **Private platform** — capta-core (company private) can depend on capta-config too; the config package stays public so others can use the same tooling.

## Name

**capta-config** is intentionally generic: it holds **all** shared config (Biome, TS, EditorConfig), not only one tool. When you add more shared config (e.g. Vitest base, Playwright base), they can live here too.
