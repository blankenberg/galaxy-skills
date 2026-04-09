---
name: update-usegalaxy-tool
description: Update a ToolShed tool revision in the usegalaxy-tools repository by locating the correct changeset, editing section YAML files, regenerating lock files, and preparing a commit without pushing.
---

# Update UseGalaxy Tool

Use this skill when working in a clone of `galaxyproject/usegalaxy-tools` and the task is to add or update a ToolShed tool in one or more section files.

## When to Use This Skill

- Add a new ToolShed tool to one or more sections
- Update an existing tool to a newer ToolShed revision
- Create a new section file pair for a tool
- Remove a tool from sections it should no longer appear in

## Inputs to Collect

Before editing, identify:

- Tool name
- ToolShed owner
- Requested version, or `latest`
- Target section IDs as a comma-separated list

Example:

```text
diamond bgruening 2.1.22 metagenomic_analysis,proteomics
```

## Workflow

### 1. Confirm repository layout

Scan the current working directory for `usegalaxy.org/` and/or `test.galaxyproject.org/`.

- If neither exists, stop and report that the current directory does not look like `usegalaxy-tools`
- If one exists, operate on that toolset
- If both exist, default to both unless the user specifies otherwise

### 2. Resolve the ToolShed revision

Use the main ToolShed API to map the requested version to an installable changeset revision.

Suggested API flow:

```bash
curl -s "https://toolshed.g2.bx.psu.edu/api/repositories?name=$TOOL_NAME&owner=$OWNER"
curl -s "https://toolshed.g2.bx.psu.edu/api/repositories/$REPO_ID/installable_revisions"
curl -s "https://toolshed.g2.bx.psu.edu/api/repositories/$REPO_ID/changeset_revision/$HASH"
```

Match the requested version against revision metadata.

- Check `tool_versions` keys
- Also check any `tools[].version` values
- If the requested version is `latest`, use the last installable revision and report the resolved version

Report the result clearly before editing:

```text
Found revision: <hash> (version <version>)
```

If network access is unavailable in the current environment, say so explicitly and stop rather than guessing.

### 3. Find current occurrences

Search all relevant `.yml` and `.yml.lock` files for the tool.

Typical search:

```bash
grep -rl "name: <tool_name>" usegalaxy.org test.galaxyproject.org
```

Summarize:

- Which sections already contain the tool
- Which revisions are currently locked
- Whether any target sections already exist

### 4. Compute the edit plan

For each requested section:

| Situation | Action |
|-----------|--------|
| Section exists, tool present | Add the new revision to the lock entry |
| Section exists, tool absent | Add the tool to both `.yml` and `.yml.lock` |
| Section file pair does not exist | Create new `.yml` and `.yml.lock` files |
| Tool appears in a section not requested | Remove it only if the user asked for that cleanup |

Present the planned file changes before editing when the request is ambiguous or when removals are involved.

### 5. Edit section files

Read `references/file-formats.md` in this skill directory before making format-sensitive edits.

Apply these rules:

- `.yml` contains the unlocked tool list
- `.yml.lock` contains the same tool plus `revisions`
- Keep YAML indentation consistent with existing files
- Keep `revisions` sorted alphabetically
- Preserve unrelated entries

When adding a tool to `.yml`:

```yaml
- name: TOOL_NAME
  owner: OWNER
```

When adding a tool to `.yml.lock`:

```yaml
- name: TOOL_NAME
  owner: OWNER
  revisions:
  - CHANGESET_HASH
  tool_panel_section_id: SECTION_ID
  tool_panel_section_label: SECTION_LABEL
```

When creating a new section file pair, use the templates and section ID rules from `references/file-formats.md`.

### 6. Regenerate or validate lock files

Prefer the target repository's documented workflow for regenerating and validating lock files.

For `galaxyproject/usegalaxy-tools`, the repository README documents:

```bash
make TOOLSET=<server_name> fix
make TOOLSET=<server_name> fix-no-deps
make TOOLSET=<server_name> lint
```

Use `fix` for the normal "latest version" workflow. Use `fix-no-deps` only when intentionally pinning a specific revision and then review the resulting `.yml.lock` changes carefully.

If a repository exposes a lower-level helper such as `scripts/fix_lockfile.py`, it can be used when appropriate, but prefer the repo's top-level documented commands over internal implementation details.

After regeneration or linting, review the diff and flag unexpected reordering or unrelated normalization.

### 7. Prepare commit, but do not push

If the user asked for a commit:

- Create or switch to a branch like `update_<tool_name>_<version>`
- Stage the changed files
- Commit with a message like `Update <tool_name> to <version> in <sections>`

Do not push and do not open a PR unless the user explicitly asks.

## References

- `references/file-formats.md` for `.yml` and `.yml.lock` structure
- The target repository's own documented fix and lint workflow

## Troubleshooting

| Problem | Cause | Fix |
|---------|-------|-----|
| ToolShed repository lookup returns an empty array | Tool name or owner is wrong | Re-check the ToolShed repository name and owner |
| No revision matches the requested version | The requested version string does not match ToolShed metadata exactly | Inspect available revision metadata or use `latest` first |
| Lockfile regeneration changes unrelated entries | Existing lockfile was unsorted or stale | Review the diff and call out normalization separately |
| YAML parse errors appear after editing | Indentation or list structure is wrong | Re-check formatting against existing files and `references/file-formats.md` |
| The documented validation command is unavailable | The repository layout differs from expectations or dependencies are missing | Report what command failed and avoid claiming automated validation ran |
