# How to Use Lineage

This page explains the simple flow.

## 1. Create Or Receive A Package

A Lineage package is a normal folder with a `lineage.yaml` manifest.

```text
package/
├── lineage.yaml
├── skills/
├── workflows/
├── agents/
├── policies/
├── references/
└── adapters/
```

These folders are plain on purpose. You should be able to inspect what a package contains.

## 2. Initialize Local Lineage State

```bash
lineage init user
```

For a named workspace:

```bash
lineage init workspace <name>
```

## 3. Create A Package

```bash
lineage package init resume-workflow
```

Then add the package files, skills, workflows, references, policies, or adapters that belong to that environment.

## 4. Enable A Package In A Project

From the project where you want to use the package:

```bash
lineage enable ./resume-workflow
```

This records the package in `.lineage/config.yaml`.

## 5. Preview The Launch Plan

```bash
lineage run claude --dry-run
lineage run codex --dry-run
```

The dry run shows which provider, project config, and packages Lineage would use.

## 6. Run Through A Provider

Lineage can install shims so normal provider commands enter Lineage first:

```bash
lineage install-shims
```

Then put the shim directory before existing provider binaries in `PATH`.

## Safety Rule

Do not package secrets, credentials, provider login state, private prompts, `.env` values, or machine-local cache files.

If a workflow needs receiver-specific values, package a template or setup prompt instead.
