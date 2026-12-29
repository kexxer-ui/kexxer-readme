# Kexxer README

[README guidance](https://github.com/kexxer-ui/kexxer-readme/blob/main/docs/readme-document-guidance.md)

Guidance version: 0.4.0

## Overview

`kexxer-readme` defines a lightweight convention for concise repository README
files maintained collaboratively by people and AI agents. It also provides
shared VS Code settings.

## Developer Notes

### README Document Guidance

- [README Document Guidance](docs/readme-document-guidance.md) defines the
  authoritative format and synchronization rules.
- Repository READMEs link to the guidance and record the version they follow
  instead of embedding its rules.

### VS Code Settings

- [`.vscode/settings.json`](.vscode/settings.json) is the source for shared
  settings. It defaults to two spaces with indentation detection off.
- To customize a setting, append `// custom setting` or
  `// custom setting: <description>` after its value and any trailing comma.
- When updating, preserve the destination’s marked settings and comments. Skip
  custom settings from the source and sync the rest.
