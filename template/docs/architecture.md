# Architecture

This document says where code goes and how the projects reference each other. Read it before you add a project or a reference.

## Folders

| Path | Content |
|---|---|
| `src/<Name>/` | One library, project `ABox.<Name>.csproj` |
| `src/Directory.Build.props` | Version and package data of all libraries |
| `tests/<Name>.Tests/` | The tests of one library |
| `tests/Packages/` | An app that uses only the packages |
| `scripts/` | The version and the API check. They are base files: follow `docs/workflow.md` |
| `docs/` | The guides |

## Build output

- Build output, packages and test results go to `artifacts/`.
- Git ignores this folder. Never commit a generated file.
