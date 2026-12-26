# Changelog

This project adheres to [Semantic Versioning](https://semver.org/).

## [0.15.5](https://github.com/arlequins/beat-agent/compare/v0.15.4...v0.15.5) (2026-12-26)


### Bug Fixes

* **deps:** address dependency security alerts ([#92](https://github.com/arlequins/beat-agent/issues/92)) ([543a265](https://github.com/arlequins/beat-agent/commit/543a265b9e0d1d70a6f654db720b7289697d38f3))
* **deps:** secure remaining dependencies ([#94](https://github.com/arlequins/beat-agent/issues/94)) ([3fb9afa](https://github.com/arlequins/beat-agent/commit/3fb9afaa7f56f9c38a8b49e28458286f25799eee))

## [0.15.4](https://github.com/arlequins/beat-agent/compare/v0.15.3...v0.15.4) (2026-12-12)


### Bug Fixes

* **deps:** align MCP server declaration with patched runtime ([#89](https://github.com/arlequins/beat-agent/issues/89)) ([70d0991](https://github.com/arlequins/beat-agent/commit/70d0991fa76fa7ae0fec0d199e329d50f30de6b8))
* **deps:** patch web and transitive dependencies ([#88](https://github.com/arlequins/beat-agent/issues/88)) ([5955948](https://github.com/arlequins/beat-agent/commit/5955948f2da4ce4b501ec39e8b55091f17fd62e8))

## [0.15.3](https://github.com/arlequins/beat-agent/compare/v0.15.2...v0.15.3) (2026-11-09)


### Bug Fixes

* **cache:** bypass oversized S3 cache writes ([#86](https://github.com/arlequins/beat-agent/issues/86)) ([2e0b454](https://github.com/arlequins/beat-agent/commit/2e0b454ea620737135037b4f1694e7a74ba49fd6))

## [0.15.2](https://github.com/arlequins/beat-agent/compare/v0.15.1...v0.15.2) (2026-10-31)


### Bug Fixes

* resolve dependency security findings and pending update conflicts ([#85](https://github.com/arlequins/beat-agent/issues/85)) ([15e89f0](https://github.com/arlequins/beat-agent/commit/15e89f00b6a843d1d2ad5369fed493329d275991))
* use maintained S3-compatible test images ([#83](https://github.com/arlequins/beat-agent/issues/83)) ([7e6c3c8](https://github.com/arlequins/beat-agent/commit/7e6c3c8117465cc78b38b1a96d4e47d26d5de754))

## [0.15.1](https://github.com/arlequins/beat-agent/compare/v0.15.0...v0.15.1) (2026-09-10)


### Bug Fixes

* **ci:** skip unconfigured sandbox smoke endpoints ([0bff8d9](https://github.com/arlequins/beat-agent/commit/0bff8d920ba9bc37de0cfc120fe676a52fd5b89c))

## [0.15.0](https://github.com/arlequins/beat-agent/compare/v0.14.0...v0.15.0) (2026-08-24)


### Features

* complete agent production hardening ([#79](https://github.com/arlequins/beat-agent/issues/79)) ([9af8b4d](https://github.com/arlequins/beat-agent/commit/9af8b4d73454832eda29e05ffcd7b148f52935cb))

## [0.14.0](https://github.com/arlequins/beat-agent/compare/v0.13.1...v0.14.0) (2026-08-24)


### Features

* **gourmet:** expose draft image counts to Beat Agent ([451869f](https://github.com/arlequins/beat-agent/commit/451869fa1ec9034d18d53f51ea7d09693bc313b0))

## [0.13.1](https://github.com/arlequins/beat-agent/compare/v0.13.0...v0.13.1) (2026-08-22)


### Bug Fixes

* **auth:** persist login across token expiry ([bbe810d](https://github.com/arlequins/beat-agent/commit/bbe810d4affd1f073ca9acfa2b48bfa97df55005))
* **auth:** restore persisted sessions after token expiry ([e64ff60](https://github.com/arlequins/beat-agent/commit/e64ff602820cacaa4751637537af8f6d6e5d27ae))

## [0.13.0](https://github.com/arlequins/beat-agent/compare/v0.12.4...v0.13.0) (2026-08-22)


### Features

* **chat:** make streamed requests retry-safe ([#73](https://github.com/arlequins/beat-agent/issues/73)) ([1a50a0a](https://github.com/arlequins/beat-agent/commit/1a50a0ad19a612175506447d0ad90aa4f6747b7c))

## [0.12.4](https://github.com/arlequins/beat-agent/compare/v0.12.3...v0.12.4) (2026-08-22)


### Bug Fixes

* **web:** flush final agent stream event ([0af52a6](https://github.com/arlequins/beat-agent/commit/0af52a63924bf72d8cdfc138953d4732ccc2cb3e))

## [0.12.3](https://github.com/arlequins/beat-agent/compare/v0.12.2...v0.12.3) (2026-08-22)


### Bug Fixes

* **api:** pin CloudWatch alarm names ([#68](https://github.com/arlequins/beat-agent/issues/68)) ([dbfd89e](https://github.com/arlequins/beat-agent/commit/dbfd89e310612f129d54a0445781b832257259c5))

## [0.12.2](https://github.com/arlequins/beat-agent/compare/v0.12.1...v0.12.2) (2026-08-22)


### Bug Fixes

* **api:** tag production alarms explicitly ([#66](https://github.com/arlequins/beat-agent/issues/66)) ([92068bb](https://github.com/arlequins/beat-agent/commit/92068bba5329f2e87ccd2b873f1710716c9d3bb7))

## [0.12.1](https://github.com/arlequins/beat-agent/compare/v0.12.0...v0.12.1) (2026-08-22)


### Bug Fixes

* scope weekly evaluation rule ([#64](https://github.com/arlequins/beat-agent/issues/64)) ([e6a48dd](https://github.com/arlequins/beat-agent/commit/e6a48dd19fcef9578a1ba7a4e6c1f50b708ea738))

## [0.12.0](https://github.com/arlequins/beat-agent/compare/v0.11.2...v0.12.0) (2026-08-22)


### Features

* **agent:** add durable asynchronous operations ([#62](https://github.com/arlequins/beat-agent/issues/62)) ([c961a34](https://github.com/arlequins/beat-agent/commit/c961a34004e9b3b45416c33b3f3d2863384b664f))

## [0.11.2](https://github.com/arlequins/beat-agent/compare/v0.11.1...v0.11.2) (2026-08-18)


### Bug Fixes

* upgrade GitHub Pages actions ([8d487a6](https://github.com/arlequins/beat-agent/commit/8d487a6627a5faf477b93659102757dc33afe7e9))

## [0.11.1](https://github.com/arlequins/beat-agent/compare/v0.11.0...v0.11.1) (2026-08-18)


### Bug Fixes

* upgrade GitHub Actions runtimes ([41ae61a](https://github.com/arlequins/beat-agent/commit/41ae61af4a7012851d689257679984be9f5548fa))

## [0.11.0](https://github.com/arlequins/beat-agent/compare/v0.10.0...v0.11.0) (2026-08-18)


### Features

* improve chat composer and response rendering ([8fbbb6d](https://github.com/arlequins/beat-agent/commit/8fbbb6d1d9c8d73cd991cfc84ab9da008866fbe5))

## [0.10.0](https://github.com/arlequins/beat-agent/compare/v0.9.0...v0.10.0) (2026-08-16)


### Features

* align chat UI with ChatGPT ([#54](https://github.com/arlequins/beat-agent/issues/54)) ([9d6be1f](https://github.com/arlequins/beat-agent/commit/9d6be1f04e5d678549da71de8b6c067fb23b5bbf))

## [0.9.0](https://github.com/arlequins/beat-agent/compare/v0.8.6...v0.9.0) (2026-08-16)


### Features

* widen Beat chat layout ([#52](https://github.com/arlequins/beat-agent/issues/52)) ([aad1c82](https://github.com/arlequins/beat-agent/commit/aad1c8258b332723603d03a7661e20e1865e8b41))

## [0.8.6](https://github.com/arlequins/beat-agent/compare/v0.8.5...v0.8.6) (2026-08-15)


### Bug Fixes

* hide internal reasoning from chat ([#50](https://github.com/arlequins/beat-agent/issues/50)) ([deeccf4](https://github.com/arlequins/beat-agent/commit/deeccf46d85055ae6ee967ad73f59d4e27335bba))

## [0.8.5](https://github.com/arlequins/beat-agent/compare/v0.8.4...v0.8.5) (2026-08-15)


### Bug Fixes

* make Bedrock tool calls compatible ([#48](https://github.com/arlequins/beat-agent/issues/48)) ([8ea6371](https://github.com/arlequins/beat-agent/commit/8ea637156f54db10f6a8e59f5e5d3fa264bf503f))

## [0.8.4](https://github.com/arlequins/beat-agent/compare/v0.8.3...v0.8.4) (2026-08-14)


### Bug Fixes

* **api:** avoid duplicate production CORS headers ([2a8a3af](https://github.com/arlequins/beat-agent/commit/2a8a3af5554036123e8c51a414b14127f819e6d1))
* **api:** disable Function URL default CORS ([f301d17](https://github.com/arlequins/beat-agent/commit/f301d17528077c13c558c5122bd2742847836387))

## [0.8.3](https://github.com/arlequins/beat-agent/compare/v0.8.2...v0.8.3) (2026-08-14)


### Bug Fixes

* **ci:** accept current Google authorization redirect ([75a6cad](https://github.com/arlequins/beat-agent/commit/75a6cade7bc513625461e4ac52e7a9cd861ae4e6))

## [0.8.2](https://github.com/arlequins/beat-agent/compare/v0.8.1...v0.8.2) (2026-08-14)


### Bug Fixes

* **ci:** inject protected production Bedrock variables ([aaaf86e](https://github.com/arlequins/beat-agent/commit/aaaf86e0bd5f8c4f1f4da34ecc8638f903e42447))

## [0.8.1](https://github.com/arlequins/beat-agent/compare/v0.8.0...v0.8.1) (2026-08-14)


### Bug Fixes

* **auth:** include nonce in OIDC authorize request ([a3d57d0](https://github.com/arlequins/beat-agent/commit/a3d57d008d67b1c55e2e25c63cdd608f1361bc37))

## [0.8.0](https://github.com/arlequins/beat-agent/compare/v0.7.0...v0.8.0) (2026-08-13)


### Features

* **mcp:** add official sdk and protected endpoint ([c49bac6](https://github.com/arlequins/beat-agent/commit/c49bac6e15a85e1fbdd106b63e622af245a43c99))
* **mcp:** add official SDK and protected endpoint ([ecedf30](https://github.com/arlequins/beat-agent/commit/ecedf309fb7dbae1cd1354c0e0cab168edcbf6ae))

## [0.7.0](https://github.com/arlequins/beat-agent/compare/v0.6.3...v0.7.0) (2026-08-13)


### Features

* configure production Nova Lite model ([#33](https://github.com/arlequins/beat-agent/issues/33)) ([df12f75](https://github.com/arlequins/beat-agent/commit/df12f752fb2ed265aed56bf3b87053a93d545cf1))

## [0.6.3](https://github.com/arlequins/beat-agent/compare/v0.6.2...v0.6.3) (2026-08-13)


### Bug Fixes

* deploy production web through Pages ([#30](https://github.com/arlequins/beat-agent/issues/30)) ([e3c0888](https://github.com/arlequins/beat-agent/commit/e3c08881c00a0e5961596fc945c26e33dcf1d457))

## [0.6.2](https://github.com/arlequins/beat-agent/compare/v0.6.1...v0.6.2) (2026-08-13)


### Bug Fixes

* align production OIDC issuer with Beat ([#27](https://github.com/arlequins/beat-agent/issues/27)) ([1aba97e](https://github.com/arlequins/beat-agent/commit/1aba97ed84cd9f363c74027cdfdac8d7856a639f))
* configure Function URL CORS ([#25](https://github.com/arlequins/beat-agent/issues/25)) ([c9b9b95](https://github.com/arlequins/beat-agent/commit/c9b9b953ccd5a35bfbadd25c4f094f7c81c97aa3))
* honor Function URL CORS methods ([#26](https://github.com/arlequins/beat-agent/issues/26)) ([2a05924](https://github.com/arlequins/beat-agent/commit/2a0592406a6ae1045a81cc090ec507b1cf03fe07))
* keep production CORS origin explicit ([#20](https://github.com/arlequins/beat-agent/issues/20)) ([ce24fb7](https://github.com/arlequins/beat-agent/commit/ce24fb7862612912a0c0330cd643c4da53bf600c))
* pass public OIDC authority to web builds ([#28](https://github.com/arlequins/beat-agent/issues/28)) ([208830e](https://github.com/arlequins/beat-agent/commit/208830eaf072e8e74dce19571c42489d94892896))

## [0.6.1](https://github.com/arlequins/beat-agent/compare/v0.6.0...v0.6.1) (2026-08-13)


### Bug Fixes

* bind production deployment to environment secrets ([e84020d](https://github.com/arlequins/beat-agent/commit/e84020d91ef2dc9fab36ea09f757200f65613132))
* build Pages workspace dependencies ([8903954](https://github.com/arlequins/beat-agent/commit/8903954b0ef837ccb416100e6ad9a6f5bd10e021))
* build workspace dependencies before production deploy ([0eac294](https://github.com/arlequins/beat-agent/commit/0eac2947fe0c14d0d0672e0acd30c774696e8870))
* create alarms only with notification target ([fe1af1d](https://github.com/arlequins/beat-agent/commit/fe1af1dc063d9dc50c510e9ac44548656e3193c4))
* name production data and alarm resources ([f71047b](https://github.com/arlequins/beat-agent/commit/f71047b2da619ba3d1a8c15b6a4bc17822fedb6f))

## [0.6.0](https://github.com/arlequins/beat-agent/compare/v0.5.0...v0.6.0) (2026-08-12)


### Features

* **web:** publish Beat Agent on GitHub Pages ([#10](https://github.com/arlequins/beat-agent/issues/10)) ([e9d70aa](https://github.com/arlequins/beat-agent/commit/e9d70aae3ca2c6915b73d0e28b37213300a4a8e4))

## [0.5.0](https://github.com/arlequins/beat-agent/compare/v0.4.2...v0.5.0) (2026-08-12)


### Features

* integrate Beat OIDC logout contract ([#8](https://github.com/arlequins/beat-agent/issues/8)) ([2bb8644](https://github.com/arlequins/beat-agent/commit/2bb8644e4cdd880c5ac3eba42f10b5f4933ffa9d))

## [0.4.2](https://github.com/arlequins/beat-agent/compare/v0.4.1...v0.4.2) (2026-08-04)


### Bug Fixes

* dispatch release verification with repository context ([#6](https://github.com/arlequins/beat-agent/issues/6)) ([01b82de](https://github.com/arlequins/beat-agent/commit/01b82dea8171655422a5fff96a04011d81038535))

## [0.4.1](https://github.com/arlequins/beat-agent/compare/v0.4.0...v0.4.1) (2026-08-04)


### Bug Fixes

* verify release tags automatically ([#4](https://github.com/arlequins/beat-agent/issues/4)) ([d2d944f](https://github.com/arlequins/beat-agent/commit/d2d944f2ad9f0b43c0ad4d6c894ed157e57f8623))

## [0.4.0](https://github.com/arlequins/beat-agent/compare/v0.3.0...v0.4.0) (2026-08-04)


### Features

* establish Beat local assistant ([#1](https://github.com/arlequins/beat-agent/issues/1)) ([a2be7ec](https://github.com/arlequins/beat-agent/commit/a2be7ec1ae39588763f4ebfc1ccbce84c156a2b3))

## [0.3.0](https://github.com/arlequins/beat-agent/compare/v0.2.0...v0.3.0) (2026-07-26)


### Features

* complete local-first agent platform template ([cc74804](https://github.com/arlequins/beat-agent/commit/cc74804bff42c35686ac2b2aaed3af443ecc5270))

## [0.2.0](https://github.com/arlequins/beat-agent/compare/v0.1.0...v0.2.0) (2026-07-26)


### Features

* complete local RAG operations ([2c36958](https://github.com/arlequins/beat-agent/commit/2c36958d720d9604bdc7f581805714c09973ddd0))


### Bug Fixes

* document local embedding configuration ([1d512cf](https://github.com/arlequins/beat-agent/commit/1d512cf8369ddef54adfd1dd91f3f7bb46dac6af))

## [0.1.0](https://github.com/arlequins/beat-agent/compare/v0.0.1...v0.1.0) (2026-07-26)


### Features

* manage workspace documents and citations ([988b380](https://github.com/arlequins/beat-agent/commit/988b380b60c02b5af46e7a1a7945fb8471f054ae))


### Bug Fixes

* harden local agent feedback and e2e isolation ([56f6c25](https://github.com/arlequins/beat-agent/commit/56f6c25e3b795a12d53a7b87d33b1e019e22e93a))
* keep auth in minimal agent template ([4e6a74e](https://github.com/arlequins/beat-agent/commit/4e6a74e7cc80e747b10d7ce4534ef8571da91aba))
* make tag publishing idempotent ([54c774e](https://github.com/arlequins/beat-agent/commit/54c774ed4083b948ab09297814726ec23e9ff3ea))
* qualify required auth feature matrix ([389aa06](https://github.com/arlequins/beat-agent/commit/389aa06afd9dc7e3ae5978e342ce1927b7c80634))
* support generated agent contract extensions ([a5e7ec3](https://github.com/arlequins/beat-agent/commit/a5e7ec38e0971bda3eb75aeb58deaa4cf89249c5))

## [0.0.1] - 2026-07-26

### Added

- Initial generic conversational-agent template with workspace-scoped chat,
  PostgreSQL persistence, local Ollama streaming, local text-document RAG, and
  durable citations.
- Provider-neutral model, memory, knowledge, vector, and workflow ports, plus
  optional SST definitions for ingestion, feedback investigation, and weekly
  evaluation.
- CI, security scanning, preview/production SST deployment workflows, and
  Release Please automation gated on successful CI.

## [1.1.2](https://github.com/arlequins/beat-agent/compare/v1.1.1...v1.1.2) (2026-07-23)


### Bug Fixes

* **ci:** upgrade release action to Node 24 ([#52](https://github.com/arlequins/beat-agent/issues/52)) ([07cba06](https://github.com/arlequins/beat-agent/commit/07cba06ca9b65877d6e378f16227c5550c2496c5))

## [1.1.1](https://github.com/arlequins/beat-agent/compare/v1.1.0...v1.1.1) (2026-07-23)


### Bug Fixes

* **ci:** align release tag format ([#50](https://github.com/arlequins/beat-agent/issues/50)) ([31db2f9](https://github.com/arlequins/beat-agent/commit/31db2f9f257c16137be05446eb7fa2b395138923))
* **ci:** enable releases with GitHub token ([#48](https://github.com/arlequins/beat-agent/issues/48)) ([c6ae828](https://github.com/arlequins/beat-agent/commit/c6ae82812d4a20ec55758d67254f73aa01172857))
* **tooling:** redact secret synchronization logs ([#46](https://github.com/arlequins/beat-agent/issues/46)) ([bd52104](https://github.com/arlequins/beat-agent/commit/bd5210452d889ae3382326d6d21bcfdd6bdfdf16))

## [1.1.0] - 2026-07-22

### Added

- Interactive OpenAPI documentation with an API request explorer and browser E2E coverage.
- Clean Architecture feature generator for domain, port, use-case, adaptor, composition, router, and test scaffolding.
- Provider-neutral asynchronous messaging ports with in-memory and AWS adaptors.
- Retry-safe mutation support backed by idempotency keys and optimistic content versioning.
- Resilient S3 cache policies for stale reads, retry backoff, request coalescing, and observability hooks.
- Isolated database integration tests powered by Testcontainers.
- Responsive Playwright visual regression coverage for desktop and mobile layouts.
- Template doctor and feature-matrix checks for generated project qualification.

### Changed

- Standardized application errors across the service, tRPC, and Hono API layers.
- Enforced dead-code and dependency analysis in local tooling and CI.
- Expanded CI to validate database migrations, generated presets, architecture boundaries, Storybook, and browser workflows.

### Fixed

- Made template environment-file updates atomic.
- Stabilized cross-platform visual snapshots with fixed viewport baselines and platform rendering tolerance.

## [1.0.1] - 2026-04-10

### Added

- **`@arlequins/shared`** — cross-cutting helpers; exports `runDrizzleSeeds` from `@arlequins/shared/seed` for TypeScript-based Drizzle seeds (ledger table, `SST_STAGE` via `resolveDeployStage()`).
- **`@arlequins/types`** — shared types including `SeedContext` / `SeedRun` for seed modules.

### Changed

- **`@arlequins/db-backbone`** — `scripts/seed.ts` delegates to `runDrizzleSeeds`; seed files live under `packages/db-backbone/scripts/seeds/*.ts` (default export). Drizzle-related dependencies use **`catalog:`** entries.
- **Root `pnpm-workspace.yaml`** — `catalog` lists `drizzle-orm`, `drizzle-zod`, `drizzle-kit`, `postgres`, and `tsx` for consistent versions across packages.

### Docs

- Root [`README.md`](./README.md): database seed command, packages index link, pnpm catalog note.
- [`packages/README.md`](./packages/README.md), [`packages/db-backbone/README.md`](./packages/db-backbone/README.md), [`packages/shared/README.md`](./packages/shared/README.md), [`packages/types/README.md`](./packages/types/README.md).

## [1.0.0] - 2026-04-09

### Summary

- **Initial stable release.** Inspired by T3 / [create-t3-turbo](https://github.com/t3-oss/create-t3-turbo), but AWS deployment, batch jobs, and shared packages diverge significantly (see README _How this differs from a stock T3 template_).

### Included

- **Apps:** `apps/web` (Next.js static export + tRPC client), `apps/api` (TanStack Start + tRPC + Nitro on AWS), `apps/batch` (SST Step Functions + Lambda + EventBridge Cron).
- **Shared packages:** `@arlequins/db-backbone`, `@arlequins/trpc`, `@arlequins/ui`, `@arlequins/env`, `@arlequins/validators`, `@arlequins/types`, `@arlequins/shared`, etc.
- **Infrastructure:** SST (Ion) on AWS; `tooling/sst-bootstrap` for Secrets Manager ↔ root `.env` sync.
- **Tooling:** Turborepo, pnpm workspaces, and Biome.

### Docs

- Root README updated with tech stack, T3 divergence note, and repository layout.
