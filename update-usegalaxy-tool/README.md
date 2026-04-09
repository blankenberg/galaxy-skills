# Update UseGalaxy Tool Skill

Add or update a Galaxy ToolShed tool revision in the [usegalaxy-tools](https://github.com/galaxyproject/usegalaxy-tools) repository.

## What This Skill Does

Guides an AI agent through the workflow of updating a ToolShed tool in `usegalaxy-tools`: resolve the correct changeset revision from the ToolShed API, inspect existing section files, edit `.yml` and `.yml.lock` entries, run the repository's documented fix and lint commands, and optionally prepare a commit.

The skill covers four common cases:

- Add a revision to an existing tool
- Add a tool to an existing section
- Create a new section file pair
- Remove a tool from sections when the user explicitly asks for that cleanup

## Files

| File | Purpose |
|------|---------|
| `SKILL.md` | Main skill definition, workflow, and troubleshooting guidance |
| `references/file-formats.md` | `usegalaxy-tools` YAML formats, section ID derivation, ToolShed API endpoints, and lockfile expectations |

## Usage

The skill expects four core inputs:

```text
tool-name  owner  version  sections
```

Examples:

- `diamond bgruening 2.1.22 metagenomic_analysis,proteomics`
- `fastp iuc latest ngs_mapping`
- `multiqc iuc 1.24.1 quality_control`

Use `latest` to resolve the most recent installable ToolShed revision.

## Workflow Overview

1. Detect the available toolset directories
2. Resolve the ToolShed changeset revision
3. Find existing occurrences of the tool
4. Compute the edit plan
5. Update `.yml` and `.yml.lock` files
6. Run the repository's documented fix and lint workflow
7. Prepare a commit if requested, but do not push

## Key Concepts

### Toolset directories

The `usegalaxy-tools` repo contains one directory per Galaxy server:

- `usegalaxy.org/` for production
- `test.galaxyproject.org/` for test

Each contains per-section `.yml` and `.yml.lock` file pairs.

### ToolShed API

The skill resolves tool revisions via three API calls:

1. `GET /repositories?name={name}&owner={owner}`
2. `GET /repositories/{id}/installable_revisions`
3. `GET /repositories/{id}/changeset_revision/{hash}`

### Section ID derivation

Section filenames and IDs are derived from the human-readable label by lowercasing and replacing non-alphanumeric characters with `_`.

Examples:

- `Metagenomic Analysis` -> `metagenomic_analysis`
- `RNA-seq` -> `rna_seq`

### Fix and lint workflow

For `galaxyproject/usegalaxy-tools`, prefer the top-level commands documented by the repository:

```bash
make TOOLSET=<server_name> fix
make TOOLSET=<server_name> fix-no-deps
make TOOLSET=<server_name> lint
```

Use `fix` for the usual latest-version workflow. Use `fix-no-deps` when intentionally pinning a specific revision, then review the resulting `.yml.lock` changes carefully.

If lower-level helper scripts exist, treat them as implementation details rather than the primary documented interface.

## Prerequisites

- Working in a clone of [galaxyproject/usegalaxy-tools](https://github.com/galaxyproject/usegalaxy-tools)
- Python 3 and whatever dependencies the target repo's fix/lint workflow requires
- Network access to `toolshed.g2.bx.psu.edu` for revision lookup

## Troubleshooting

| Problem | Fix |
|---------|-----|
| ToolShed API returns empty data | Re-check the tool name and owner |
| No revision matches the requested version | Resolve `latest` first or inspect revision metadata |
| Fix or lint reorders unrelated tools | Review the diff and treat normalization separately |
| Tool appears in unexpected sections | Re-check all occurrences before editing |
| YAML parse errors after editing | Compare against existing section files and `references/file-formats.md` |
| Documented fix or lint commands fail | Report the exact command failure and avoid claiming automated validation ran |
