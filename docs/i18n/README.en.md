# omp-remorse / omp-ulw — Overview and getting started

[English](https://github.com/remorser58/omp-remorse/blob/main/docs/i18n/README.en.md) · [日本語](https://github.com/remorser58/omp-remorse/blob/main/docs/i18n/README.ja.md) · [한국어](https://github.com/remorser58/omp-remorse/blob/main/docs/i18n/README.ko.md) · [简体中文](https://github.com/remorser58/omp-remorse/blob/main/docs/i18n/README.zh-CN.md)

omp-remorse contains the omp-ulw extension: model-specific prompts and session-scoped ULW workflows for planning, execution, research and review in OMP.

This is a concise guide to this fork, not a full translation of the original README.

This repository is a public fork of: [dbc-hbin/omp-superkit](https://github.com/dbc-hbin/omp-superkit).

## What it does

- Enable ULW for a session and choose a dedicated workflow command when needed.
- Keep model prompt presets separate from Markdown workflow templates.
- Preserve project instructions and existing permission boundaries when adapting OMO workflows to OMP.

## Getting started

Install OMP first, clone this repository, and load index.ts with OMP's extension flag. From the cloned repository directory, use the command below. The main README lists the available slash commands.

```sh
omp -e ./index.ts
```

## Requirements and scope

This is an extension for an existing OMP installation, not a standalone model service. Compatibility depends on the host extension API. Source and individual resource licenses are recorded under upstream/ and the relevant skill directories.

## Questions and answers

### Does /ulw automatically invoke every specialist workflow?

No. The README explicitly says ordinary /ulw does not automatically enable specialist workflows; choose the relevant command.

### Where are model prompts stored?

Runtime presets are in upstream/presets.js, with OMP adaptations in presets.ts. prompts/ contains workflow invocation templates instead.

## Source documentation

- [README.md](https://github.com/remorser58/omp-remorse/blob/main/README.md)
- [index.ts](https://github.com/remorser58/omp-remorse/blob/main/index.ts)
- [presets.ts](https://github.com/remorser58/omp-remorse/blob/main/presets.ts)
- [upstream/presets.js](https://github.com/remorser58/omp-remorse/blob/main/upstream/presets.js)
- [upstream](https://github.com/remorser58/omp-remorse/tree/main/upstream)

Source baseline: [45cd8398d5ac](https://github.com/remorser58/omp-remorse/commit/45cd8398d5acfd644f6e2920671b157c39627296).
