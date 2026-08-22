# Agent Note: Fresh-clone builds install tsdown's unrun peer and derive the repository root loader-safely

Status: implemented

English | [中文](2026-08-22-fresh-clone-unrun-config-loader.zh.md)

## Problem

A fresh clone failed `pnpm run build` on Node runtimes whose binary carries no compiled TypeScript support (`process.features.typescript === false`; Ubuntu's apt-packaged Node 22.x is a common example). tsdown 0.22.2 picks its configuration-file loader with an automatic rule: native loader when the runtime supports TypeScript, otherwise the `unrun` package. tsdown declares `unrun` only as an optional peerDependency, pnpm does not install optional peers, and the root devDependencies listed tsdown's other optional peers (`tsx`, `publint`) but not `unrun` — so the first build died at the first config file with `Failed to import module "unrun". Please ensure it is installed.` The missing-peer half was reported independently in [discussion #623](https://github.com/deepseek-ai/deepseek-harness/discussions/623).

Installing `unrun` exposed a second defect in `packages/client/tsdown.client.ts`. The preset derived the repository root as `fileURLToPath(new URL('../..', import.meta.url))`. Under the native loader that derivation reaches the root from `packages/client/tsdown.client.ts`. Under the unrun loader the bundled preset receives a substituted module URL with a trailing separator (`…/packages/client/tsdown.client.ts/`), and `'../..'` over a trailing-separator path climbs one level less — landing on `…/packages/`. The manifest glob `packages/*/*/package.json` then found nothing and the first package whose production dependencies were consulted (`@deepseek-ai/dsh-api-remotes`) failed with `no packages/*/*/package.json declares the name @deepseek-ai/dsh-api-remotes`, although its manifest exists.

## Decision

Two changes, both confined to build tooling:

1. Root devDependencies install `unrun` next to tsdown's other optional peers. An optional peer the default loader selection requires is a direct dependency of this repository, not an ambient hope.
2. `REPOSITORY_ROOT` in `packages/client/tsdown.client.ts` is located by walking up from `process.cwd()` until a directory contains `pnpm-workspace.yaml`, throwing with the search rule named when none does. Both invocation forms resolve identically: a workspace build evaluates every package configuration with the repository root as the working directory, and a single-package build (`pnpm --filter <pkg> bundle`) starts in the package directory, where the upward walk finds the same root.

## Alternatives considered

- **Require a Node build with native TypeScript support and drop `unrun`.** Rejected: the engines range admits any `^22.19 || >=24` binary, distribution packages legitimately ship without compiled-in TypeScript support, and the build must work across the declared range rather than for one runtime flavor.
- **Force `--config-loader tsx` in the build scripts.** Rejected: under tsx 4 the configuration load failed with `SyntaxError: Unexpected identifier 'as'`, so that loader is not viable here today; pinning scripts to one loader also narrows what tsdown may become.
- **Keep the URL-derived root and add a fallback when the manifest scan finds nothing.** Rejected: two derivations for one value leave silent divergence between loaders; locating the root by the workspace marker is correct under both loaders and removes the ambiguity instead of repairing it after the fact.
- **Fix the URL substitution upstream in unrun/tsdown.** Deferred: bundling loaders legitimately own their `import.meta.url` substitution semantics; depending on a specific shape couples this repository's build to another project's implementation detail. Upstream remains the right place to report the trailing-separator behavior.

## Consequences

- A fresh clone builds on every Node version inside the declared engine range, including binaries without compiled TypeScript support.
- The repository root is defined operationally as "the nearest directory above the working directory containing `pnpm-workspace.yaml`"; code needing that root should reuse `findRepositoryRoot()` rather than re-deriving it from module URLs, which do not survive config-loader bundling with stable semantics.
- CI runs on a native-TypeScript Node and never exercises the unrun path end-to-end, so this fix is verified locally against that configuration ([reproduction notes](https://github.com/deepseek-ai/deepseek-harness/discussions/623)); a future CI job on a non-native Node would pin it permanently.
