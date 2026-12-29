# Kexxer README

[README guidance](https://github.com/kexxer-ui/kexxer-readme/blob/main/docs/readme-document-guidance.md)

Guidance version: 0.4.0

## Overview

`kexxer-readme` defines a lightweight convention for concise repository README
files maintained collaboratively by people and AI agents. It also provides
shared VS Code and Prettier settings and recommends coding standards.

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

### Custom Settings

- Mark each custom property on its own line after the value and any trailing
  comma. Use `// custom setting` in VS Code and `# custom setting` in Prettier.
- Optionally append `: <description>` to either marker.
- When updating, preserve the destination’s marked settings and comments. Skip
  custom settings from the source and sync the rest.
