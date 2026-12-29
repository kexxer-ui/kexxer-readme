# Kexxer README

[README guidance](https://github.com/kexxer-ui/kexxer-readme/blob/main/docs/readme-document-guidance.md)

Guidance version: 0.4.0

## Overview

`kexxer-readme` defines a lightweight convention for concise repository README
files maintained collaboratively by people and AI agents. It also provides
shared VS Code, Prettier, and pre-commit settings and recommends coding
standards.

## Developer Notes

### README Document Guidance

- [README Document Guidance](docs/readme-document-guidance.md) defines the
  authoritative format and synchronization rules.
- Repository READMEs link to the guidance and record the version they follow
  instead of embedding its rules.

### Coding Standards

- [Coding Standards](docs/coding-standards.md) recommends JavaScript conventions
  for organizing modules, writing functions, and documenting their behavior.

### Shared Configuration

- Follow the [synchronization guide](docs/configuration-synchronization.md) to
  audit or update the six standards in another repository.
- Omit settings that match tool defaults unless the project needs to enforce
  those values.
- VS Code settings cannot import a shared settings file. We sync both VS Code
  and Prettier files directly so repositories can use the same update process.

### VS Code Settings

- [`.vscode/settings.json`](.vscode/settings.json) is the source for shared
  settings. It defaults to two spaces with indentation detection off.

### Prettier Settings

- [`.prettierrc.yaml`](.prettierrc.yaml) is the source for shared Prettier
  settings.
- `proseWrap: always` makes Prettier insert line breaks in Markdown prose to fit
  the configured print width.

### Prettier Exclusions

- [`.prettierignore`](.prettierignore) defines the shared exclusions. The
  `/LICENSE` pattern preserves the root license file as written.
- Put repository-specific patterns and comments below `# custom settings`. Keep
  the marker on its own line.
- When updating, replace only the lines above the marker. For existing files
  without a marker, keep local patterns below it in their original order.

### Helm Charts

- Put new charts in `charts/<chart-name>/` at the repository root. Keep
  `Chart.yaml`, `values.yaml`, and `templates/` together there.
- The shared `charts/**/templates/` exclusion skips Go templates while Prettier
  still checks ordinary chart YAML.
- For an existing layout elsewhere, add a local exclusion for its template
  directories. Check deployment references before moving charts.

### Git Exclusions

- [`.gitignore`](.gitignore) excludes macOS `.DS_Store` files at any depth and
  the root `node_modules` directory.
- Put repository-specific patterns and comments below `# custom settings` on
  separate lines. Keep language-specific build and editor rules there.
- Update only the lines above the marker. When adopting the standard, preserve
  local rules in their original order and verify any exceptions.

### Package Configuration

- Alphabetize [package.json](package.json) keys, including nested keys, unless
  order affects behavior. Record the standard’s version under
  `kexxer-readme.package-json-configuration-version`.
- Keep scripts only when a workflow requires them. Document standalone commands
  such as `npx prettier --check .` directly.
- Prefer major-only caret ranges such as `^3` for development dependencies.
  Specify a minimum version when needed. Keep exact resolutions in
  `package-lock.json`.

### Pre-commit Checks

- [package.json](package.json) and the [Husky hook](.husky/pre-commit) define
  the shared pre-commit configuration.
- Run `npm run check:format` to check staged files without rewriting them.
  Prettier checks supported file types listed in `lint-staged`. Swift files
  require Xcode’s `xcrun swift-format`.
- When adopting or updating the checks, preserve existing project checks. Verify
  the hook before copying `pre-commit-configuration-version` under
  `kexxer-readme` in `package.json`. This version is independent of the package
  release.

### Production Docker Builds

- For npm projects with `"prepare": "husky"`, install development tools in the
  build stage. Omitting them can leave `prepare` without the Husky executable.
- Run `HUSKY=0 npm ci --include=dev` to skip Git hook setup in Docker. Run any
  required build steps, then `npm prune --omit=dev`.
- Copy the pruned `node_modules` and required application files into the runtime
  stage. Verify the final image starts without development dependencies.

### Custom Settings

- Mark each custom property on its own line after the value and any trailing
  comma. Use `// custom setting` in VS Code and `# custom setting` in
  `.prettierrc.yaml`.
- Optionally append `: <description>` to either marker.
- When updating, preserve the destination’s marked settings and comments. Skip
  custom settings from the source and sync the rest.
