# Synchronizing Kexxer Configuration

Parent document: [Kexxer README](../README.md).

Use this guide to compare one repository with Kexxer README. For an audit,
report the differences and stop before editing. For an update, apply only the
requested standards, verify the result, and report anything left open.

## 1. Identify the source and destination

Read the destination README and applicable agent instructions. Check
`git status --short` and inspect staged and unstaged changes separately.
Preserve local work and staging. If an edit would overwrite work, defer that
edit and continue with independent checks.

Use one Kexxer README revision throughout. Record its commit and identify any
local changes included in the comparison. Read the versions from that revision.
Each standard advances independently of the package release.

| Standard              | Reference                                                              | Version location                                       |
| --------------------- | ---------------------------------------------------------------------- | ------------------------------------------------------ |
| VS Code               | [settings.json](../.vscode/settings.json)                              | First comment                                          |
| Prettier              | [.prettierrc.yaml](../.prettierrc.yaml)                                | First comment                                          |
| Prettier exclusions   | [.prettierignore](../.prettierignore)                                  | First comment                                          |
| Git exclusions        | [.gitignore](../.gitignore)                                            | First comment                                          |
| Package configuration | [package.json](../package.json)                                        | `kexxer-readme` → `package-json-configuration-version` |
| Pre-commit checks     | [package.json](../package.json) and [pre-commit](../.husky/pre-commit) | `kexxer-readme` → `pre-commit-configuration-version`   |

## 2. Compare versions and behavior

Record one row per standard with the destination version, reference version,
finding, and proposed action. Compare semantic versions numerically. Compare the
shared content even when versions match.

| Finding                         | Action                                                                                                  |
| ------------------------------- | ------------------------------------------------------------------------------------------------------- |
| Missing                         | Check for equivalent configuration elsewhere before creating a file.                                    |
| Unversioned or different source | Treat as a first adoption. Identify local choices before merging.                                       |
| Older                           | Compare against the previous reference when available to distinguish local edits from upstream changes. |
| Same                            | Leave matching content alone. Report any unexplained differences.                                       |
| Newer                           | Keep the destination and locate the newer reference before updating.                                    |
| Not applicable                  | Record why the repository does not use this standard.                                                   |

Check for alternative Prettier files, workspace packages, other hook managers,
and existing CI checks. If adoption would introduce a package manager, replace a
workflow, or change an ambiguous local rule, describe the choice and ask the
owner. Do not assume an absent file means the repository needs new tooling.

## 3. Merge the selected standards

### VS Code and Prettier

Read VS Code settings as JSONC and Prettier settings as YAML. Preserve comments.
Match properties by their full path, treating dotted VS Code keys as literal
keys. A language block and a global setting can contain the same key.

1. Skip properties marked as custom in the source. For example, leave Kexxer's
   spelling list out of a new destination.
2. Keep destination properties marked with `// custom setting` or
   `# custom setting`, including descriptions and values. A marked destination
   property wins over a shared property at the same path.
3. Apply shared additions and updates. Remove obsolete shared properties only
   when their origin is clear. Preserve local properties and mark confirmed
   exceptions using the
   [custom settings convention](../README.md#custom-settings). Resolve uncertain
   differences before recording the version.

### Git and Prettier exclusions

Copy the shared section through the standalone `# custom settings` marker.
Retain the destination's entire section below it, including order, comments, and
negated patterns. Omit the source's local section.

For a first adoption, keep local rules below the marker in their original order.
Reuse an existing shared rule when doing so preserves its effect. Check
exceptions before moving or removing duplicates. For example, a local Prettier
ignore file containing only the license and two archive paths becomes:

```gitignore
# kexxer prettier ignore version: 0.2.0
# Keep repository-specific patterns below the marker when updating.
/LICENSE

# Helm templates contain Go expressions that Prettier cannot parse as YAML.
charts/**/templates/

# custom settings
/daily-archive/
/projects/completed/
```

The example illustrates placement. Always take the header from the reference.

For [Helm charts](../README.md#helm-charts), verify that Prettier skips
templates and still checks the chart metadata and values. Preserve existing
chart locations during synchronization.

### Package configuration

Follow [Package Configuration](../README.md#package-configuration). Preserve
package identity, release version, runtime dependencies, scripts used by
workflows, and unrelated metadata. Keep order-sensitive keys such as conditional
exports in their original order. Merge the two version fields independently.

### Pre-commit checks

Compare the hook, scripts, development dependencies, and lint-staged rules as
one workflow. Preserve existing checks and their failure behavior. For example,
if a hook verifies release versions, keep that check and ensure either check can
block the commit. Resolve overlapping globs and script name conflicts before
enabling the hook.

Check [production Docker builds](../README.md#production-docker-builds) for
install steps that omit Husky but still run `prepare`. Flag incompatible builds
before enabling the hook. Verify affected build paths after any change.

Use the destination's package manager and installation policy. Review the
lockfile for unexpected resolution changes. If installation requires the owner,
give the exact directory and command and leave verification pending.

## 4. Verify and record the result

- Check changed files with the installed formatters in check mode. For a
  repository-wide Prettier check, use `npx prettier --check .` when Prettier is
  installed. Report unrelated failures separately.
- Test representative included and excluded paths. Use
  `git check-ignore -v --no-index <path>` for Git and
  `npx prettier --file-info <path>` for Prettier. Check local exceptions too.
- Compare package dependency ranges with the lockfile. Inspect
  `git config --get core.hooksPath` and confirm the active hook invokes the
  expected checks. Test with valid and invalid staged examples in a disposable
  checkout. Confirm invalid formatting blocks the commit without rewriting
  files, and existing checks still run. An empty staged set proves nothing about
  file checks.
- Record each verified version in its own location. Leave unresolved standards
  at their previous version or unversioned. Recheck the final diff and confirm
  the original staging is intact.
- Repeat the comparison. A second pass should propose no further edits to
  verified standards. Report versions, preserved exceptions, checks performed,
  and any remaining decisions.
