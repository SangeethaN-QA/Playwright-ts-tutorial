# Playwright TypeScript Setup Fix

## Problem

Your `playwright.config.ts` file uses `process.env.CI` and other `process` references. TypeScript must know about Node built-in global types in order to compile that file.

In this repo, there was no `tsconfig.json` at the project root, so the TypeScript language service and compiler did not have the required project-level configuration. That meant:

- `process` was not recognized
- Node types were not enabled
- Playwright test types were not explicitly included

## What was fixed

1. Added `tsconfig.json` at the project root.
2. Enabled Node type definitions with:
   ```json
   "types": ["node", "playwright/test"]
   ```
3. Included the relevant files in the project:
   ```json
   "include": ["tests", "playwright.config.ts"]
   ```
4. Added the TypeScript 6 warning suppressor:
   ```json
   "ignoreDeprecations": "6.0"
   ```
   This silences the `moduleResolution=node10` deprecation warning in TypeScript 6.

## Why the issue happened

- `playwright.config.ts` uses Node globals like `process`.
- TypeScript only recognizes `process` when the Node type definitions are loaded.
- Without a `tsconfig.json`, the TypeScript compiler does not know to use `@types/node` or to treat `playwright.config.ts` as part of the project.

## Current `tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "ES2020",
    "module": "commonjs",
    "lib": ["ES2020", "DOM"],
    "moduleResolution": "node",
    "ignoreDeprecations": "6.0",
    "esModuleInterop": true,
    "forceConsistentCasingInFileNames": true,
    "strict": true,
    "skipLibCheck": true,
    "types": ["node", "playwright/test"]
  },
  "include": ["tests", "playwright.config.ts"]
}
```

## What to do next time

If you get the same `process` issue again:

1. Make sure `tsconfig.json` exists in the project root.
2. Confirm `@types/node` is installed as a dev dependency:
   ```bash
   npm install --save-dev @types/node
   ```
3. Ensure your `tsconfig.json` includes:
   ```json
   "types": ["node", "playwright/test"]
   ```
4. Make sure the config file and tests are included:
   ```json
   "include": ["tests", "playwright.config.ts"]
   ```

If you see the TypeScript 6 deprecation warning again, add:

```json
"ignoreDeprecations": "6.0"
```

## Summary

The root issue was missing TypeScript project configuration, not a Playwright bug. The fix was to add `tsconfig.json`, enable Node types, and include the Playwright config file in the TypeScript project.
