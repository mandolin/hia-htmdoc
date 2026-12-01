# HIA HTMDoc

HIA HTMDoc is a standards-oriented HTML documentation toolkit. It extracts
structured documentation from HTML comments and Custom Elements Manifests,
then produces HTMDoc artifacts, HIA documents and documentation source maps.

The workspace supports two usage modes:

- standalone API and CLI for ordinary HTML projects;
- a `documentation-producer` adapter for HIA project orchestration.

## Inputs

- complete HTML documents;
- HTML fragments;
- HTML `<template>` sources;
- Custom Elements Manifest JSON.

Core annotations use unprefixed tags such as `@component`, `@template`,
`@attr`, `@slot`, `@event`, `@stylehook`, `@a11y` and `@example`.

## Standalone CLI

The eight HIA HTMDoc packages were published at `1.0.0`. In an npm project
on Node.js `^22.23.4 || ^24.22.1`, install the
[HTMDoc runner](https://www.npmjs.com/package/@hia-doc/htmdoc-runner/v/1.0.0):

```sh
npm install --save-dev --save-exact @hia-doc/htmdoc-runner@1.0.0
```

Save the configuration below as `htmdoc.config.json` at the project root.
Provide `src/index.html` and `custom-elements.json`, or keep only the input
you intend to document. Run the installed command:

```sh
npm exec --offline -- htmdoc --config htmdoc.config.json
```

中文：在项目中安装正式版运行器后，配置 HTML 文件或 Custom Elements Manifest，再执行本地命令。
迁移旧配置前请参阅[迁移指南](MIGRATION.md)。

Example configuration:

```json
{
  "schemaVersion": "1.0.0",
  "workspaceRoot": ".",
  "outputDirectory": "dist/htmdoc",
  "inputs": [
    { "kind": "html", "path": "src/index.html" },
    { "kind": "custom-elements-manifest", "path": "custom-elements.json" }
  ],
  "options": {
    "emitDocSourceMap": true,
    "sourcesContentPolicy": "none"
  }
}
```

See [`examples/standalone`](examples/standalone) for all supported input kinds.

## Programmatic API

```js
import path from "node:path";
import { runHtmDoc } from "@hia-doc/htmdoc-runner";

const result = await runHtmDoc({
  workspaceRoot: process.cwd(),
  outputDirectory: path.resolve("dist/htmdoc"),
  inputs: [{ kind: "html-fragment", path: "src/card.html" }]
});
```

The current source result follows `documentation-producer-result@1.0.0`. Artifact paths
are relative to `outputDirectory` and can be consumed without exposing runtime
absolute paths.

The source producer descriptor uses `documentation-producer@1.0.0`. These
contract versions are independent of package releases; previously published
`0.1.0` packages keep their original behavior. The conformance reader accepts
the exact legacy and current result versions and rejects unknown versions.

## HIA Producer

`@hia-doc/htmdoc-producer` exports a descriptor plus one-shot `produce()`
module. HIA project tooling loads it explicitly; standalone and integrated
builds share the same runner implementation.

```js
import htmdocProducer from "@hia-doc/htmdoc-producer";
```

## Outputs

Each successful input can produce:

- `htmdoc-extraction` JSON;
- HIA core document JSON;
- direct-source `doc-source-map` JSON.

The CLI also writes `htmdoc.producer-result.json`. Source content is not
embedded by default; `sourcesContentPolicy: "embed"` requires explicit opt-in.

For owner review of HTML-authoring documentation evidence,
`@hia-doc/htmdoc-runner` also provides an optional metadata-only handoff API
and `htmdoc-handoff` CLI. This surface accepts only `sourcesContentPolicy:
"none"` and explicit stable identity/provenance metadata; it does not read or
write a consumer project, open a desktop host, fetch source, or render a UI.

The runner also provides a pure
`createHtmlAuthoringSourceCommentProjectionRequest()` adapter. It combines an
already-materialized extraction with a none-only doc-source-map entry and emits
the neutral W-P96 projection request shape. It performs no source read, parser
execution, target/host action, or network access, and the ordinary map remains
linkage-only.

## Packages

- `@hia-doc/htmdoc-spec`: annotation registry and extraction schema.
- `@hia-doc/html-parser`: parse5 parser boundary.
- `@hia-doc/html-doc-extractor`: HTML annotation extraction.
- `@hia-doc/html-doc-adapter`: HTMDoc to HIA document adapter.
- `@hia-doc/cem-adapter`: Custom Elements Manifest bridge.
- `@hia-doc/html-doc-source-map`: direct and generated source linkage helpers.
- `@hia-doc/htmdoc-runner`: standalone API, config, CLI, metadata-only HTML-authoring handoff and source-comment projection-request adapter.
- `@hia-doc/htmdoc-producer`: HIA documentation producer adapter.

Each package includes an `API.md` responsibility reference and `MIGRATION.md`.
The complete source gate verifies every root export, JSON resource and CLI
against its packaged documentation and checks real isolated tarball consumption.

## Compatibility

- Node.js `^22.23.4 || ^24.22.1`; local development is pinned to `24.22.1` with mise.
- CI release gates cover Node.js 22.23.4 and 24.22.1.
- The published `1.0.0` packages use the runtime range above. The historical
  `0.1.0` tarballs retain their original package metadata.
- parse5 `7.3.0`.
- Current source extraction/config/profile `1.0.0`, with exact historical `0.1.0-draft` reading and explicit migration; see [migration](MIGRATION.md).
- Current source documentation producer/producer-result contract `1.0.0`.
- doc-source-map output contract `1.1.0`; the owner-local conformance and
  HTML-authoring adapters also read historical `0.1.0-draft` maps. Ranged
  references declare their end boundary and column unit individually. Proven
  parse5 HTML elements use an exclusive end and UTF-16 columns; synthetic
  Custom Elements Manifest positions declare unknown precision.

## Development

```sh
npm run build:fixtures
npm test
npm run release:gate
npm run release:local-consumer:check
```

The local consumer check packs all eight public candidates, installs the
tarballs with strict Node.js engine checks into a fresh offline project, imports every package and runs a
privacy-preserving end-to-end smoke. `npm run release:bootstrap:check` performs
an anonymous completed-train check without publishing. The first registry
write was restricted to a manually dispatched, exact-commit GitHub-hosted
bootstrap with npm provenance and explicit reviewed partial-batch resume. Now,
`npm run release:registry:check` verifies package integrity, npm provenance and
a clean registry-only consumer, while `npm run release:trust:check` verifies
the per-package Trusted Publisher takeover.

## API property documentation

Producer descriptor properties and `HTMDOC_SYMBOL_KINDS` entries carry individual
English and Simplified Chinese JSDoc descriptions. Generated API references can
associate each field with its declaration and preserve its localized text.

中文：生产器描述符与HTML领域种类表逐属性提供中英文原生注释，生成文档可关联对应声明并保留各语言正文。

## License

MIT. See [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for reviewed parser
dependencies.
