---
name: typescript-authoring
description: Write, review, refactor, and test TypeScript with strict compiler checks, runtime input validation, and native ESM. Use when authoring TypeScript source or configuring its type checking, execution, or build.
---

# TypeScript Authoring

## Core principles

- Inspect the project's `tsconfig.json`, package scripts, runtime targets, and test runner before making changes. Use its established toolchain and compatibility targets. For new standalone Node.js code, default to ES2026 and Node.js 26 where supported.
- Write `.ts` source and use `.tsx` for JSX projects with an appropriate transform. Prefer ESM for new code, use `node:` prefixes for Node.js built-ins, and use `import type` and `export type` for type-only bindings. Preserve existing module formats and public API contracts.
- Prefer `const`, direct control flow, and built-in APIs. Use top-level `await` where it clarifies an entry point. Keep shared modules free of initialization that can stall importers indefinitely.

## Types and runtime boundaries

- Enable `strict` for new projects. Consider `noUncheckedIndexedAccess` for lookups that can miss and `exactOptionalPropertyTypes` when omission differs from an explicit `undefined`. Introduce stricter options in existing projects only within the scope of the change.
- Let inference handle local values. Annotate public contracts when that protects callers from accidental changes. Use `satisfies` to check a literal against a contract while retaining its inferred type. Use generics to express a relationship between types and discriminated unions to model distinct states.
- Treat untrusted inputs as `unknown`. Validate and narrow at the boundary with runtime checks or the project's existing schema validator. Check every property a narrowed type promises. Type assertions, non-null assertions, and `satisfies` provide compile-time information only.
- **Never use `any` or `as unknown as`, even for interoperability.** Prevent implicit `any` with strict checking. Use `unknown` and narrow it, model the actual type, or add a typed adapter at the boundary.
- Resolve the cause of checker errors. Use `@ts-expect-error` with a specific reason for intentional type errors, such as negative type tests.

## Match the module settings to execution

| Execution path | Module and import conventions |
| --- | --- |
| Run source directly on Node.js | Use `NodeNext` and set `"type": "module"` for ESM `.ts` files. Use actual source extensions in relative imports, such as `./config.ts`. |
| Emit JavaScript for Node.js | Use `NodeNext` and relative specifiers that resolve in the output, such as `./config.js`. If the source imports `./config.ts`, use `rewriteRelativeImportExtensions` where supported and verify the emitted entry point. |
| Bundle or transform source | Use the project's toolchain and its resolution rules. `Bundler` resolution suits projects whose bundler supports those import conventions. Run the built output in the target environment. |

- **Use `node ./scripts/task.ts` for standalone scripts with erasable TypeScript.** Node.js strips types natively, so `tsx`, `ts-node`, and a build step are unnecessary for these scripts. Run the type checker separately.
- Node.js ignores `tsconfig.json` at runtime. Use explicit type-only imports and exports. For direct execution, avoid syntax that needs code generation, including enums, constructor parameter properties, and namespaces with runtime code. Use the project's transform for JSX or other syntax that needs one. Resolve aliases through the runtime or bundler, since `tsconfig` `paths` alone leaves import specifiers unchanged. For packages consumed through `node_modules` by plain Node.js, publish JavaScript with declarations and check the package entry points from a consumer.
- **If the project already uses Vite+,** prefer `vpx ./scripts/task.ts` for consistent execution with the project's selected Node.js version. The Vite+ loader also supports project `tsconfig.json` settings such as `paths` and JSX. Run the project's type check separately.

### Example `tsconfig.json` for direct Node.js execution

Use a lockfile-pinned TypeScript version that supports `erasableSyntaxOnly` (5.8 or later), and match `@types/node` to the declared Node.js target. Set `"type": "module"` in `package.json` for this example. `ESNext` exposes the checker's latest library types, so verify any syntax and APIs against the supported runtime. For browser or framework projects, use the `lib`, `types`, and JSX settings their toolchain expects.

```json
{
  "compilerOptions": {
    "target": "ESNext",
    "module": "NodeNext",
    "lib": ["ESNext"],
    "types": ["node"],
    "strict": true,
    "noEmit": true,
    "verbatimModuleSyntax": true,
    "erasableSyntaxOnly": true,
    "allowImportingTsExtensions": true
  },
  "include": ["src/**/*.ts", "test/**/*.ts"]
}
```

## Runtime conventions

- Use `using` or `await using` when the resource and runtime support the corresponding disposal protocol. Keep resource scopes narrow and use `try/finally` for resources with explicit cleanup methods.
- Use `for await...of` for incremental consumption of async iterables. Await work in the loop when order or backpressure matters. Check how early exit affects stream cancellation or reuse.
- Prefer native `Temporal` for new date and time logic where the runtime supports it. Distinguish exact instants from calendar or wall-clock values, pass an explicit IANA zone where required, and account for DST ambiguity. Use `Intl` for localized output with explicit locale and zone when reproducibility matters.

## Testing and verification

- Use the existing test runner. For new standalone Node.js projects, prefer `node:test` and `node:assert/strict`. Test observable behavior and cover invalid input, asynchronous failure, cleanup, and date or time boundaries where relevant.
- Run the project type check and test suite. For the direct-execution example, run `tsc --noEmit` through the project's package manager and `node --test`. Running tests through Node.js does not type-check them. For emitted or bundled code, also run the build and verify its real entry point.

`src/config.ts`

```ts
export type Config = { endpoint: string };

export function parseConfig(value: unknown): Config {
  if (
    typeof value !== 'object' ||
    value === null ||
    !('endpoint' in value) ||
    typeof value.endpoint !== 'string'
  ) {
    throw new TypeError('Expected a string endpoint');
  }
  return { endpoint: value.endpoint };
}
```

`test/config.test.ts`

```ts
import { deepEqual, throws } from 'node:assert/strict';
import { test } from 'node:test';
import { parseConfig } from '../src/config.ts';

test('parseConfig accepts an endpoint string', () => {
  deepEqual(parseConfig({ endpoint: '/health' }), { endpoint: '/health' });
});

test('parseConfig rejects an invalid endpoint', () => {
  throws(() => parseConfig({ endpoint: 42 }), TypeError);
});
```

## References

- [Node.js TypeScript execution](https://nodejs.org/api/typescript.html)
- [TypeScript module resolution and compiler options](https://www.typescriptlang.org/docs/handbook/modules/guides/choosing-compiler-options.html)
- [Vite+ script execution with `vpx`](https://viteplus.dev/guide/vpx#running-scripts)
