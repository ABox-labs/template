# ABox template

The [Copier](https://copier.readthedocs.io) template of the ABox .NET repositories. It gives a new repository its first files, and gives each repository later versions of the files that all of them share.

```text
template vX ── copier copy ──► repository ── copier update ──► the same repository on vY
```

Copier needs no installation: `uvx copier` runs it.

## Files

| Kind | Files | After the first copy |
|---|---|---|
| Base | `.editorconfig`, `.gitattributes`, `.gitignore`, `global.json`, `LICENSE`, `CLAUDE.md` | An update changes them |
| Base | `docs/agents.md`, `docs/code.md`, `docs/workflow.md` | An update changes them |
| Base | `.github/workflows/ci.yml`, `publish.yml`, `scripts/version.sh`, `compatibility.sh` | An update changes them |
| Starter | `AGENTS.md`, `README.md`, the other documents | The repository owns them |
| Starter | The solution, `Directory.Build.props`, `src/`, `tests/` | The repository owns them |

## Start a new repository

1. Make an empty repository on GitHub, and clone it.
2. In its folder, run `uvx copier copy gh:ABox-labs/template .`.
3. Write the purpose of the repository in `README.md` and `AGENTS.md`.
4. Run `dotnet test --solution ABox.<Name>.slnx` and `tests/Packages/check.sh`.
5. Push the first commit to the two permanent branches: `git push origin HEAD:main HEAD:dev`.
6. Apply the settings (see "GitHub settings").
7. When the first package is ready, set the variable `NUGET_USER` and add the Trusted Publishing policy on nuget.org. Before that, each publish run fails and uses no version.

## Adopt an existing repository

1. If the repository has no branch `dev`, make it from `main`.
2. On a short branch from `dev`, run `uvx copier copy -d new_repo=false gh:ABox-labs/template .`. It writes only the base files.
3. Read the diff. The base files replace local changes.
4. Move each local line to a file that the repository owns, for example a `.gitignore` in a subfolder.
5. Make sure that `src/` has one `Version` property, and that `tests/Packages/check.sh <version>` packs into `artifacts/feed`.
6. Open a PR to `dev`. After its merge, apply the settings (see "GitHub settings").

## Update a repository

Run `uvx copier update` in a clean work folder. Copier merges the change of the template with the local changes. If both changed the same lines, it writes conflict markers.

## Change the template

1. Change the files in `template/`, in a PR. A file that ends with `.jinja` can use the answers of `copier.yml`, for example `[[ name ]]`.
2. After the merge, push a tag `v<major>.<minor>.<patch>`. Copier uses the newest tag, not `main`.

| Version part | Change |
|---|---|
| Major | A repository must change its code or its settings |
| Minor | A new rule or file |
| Patch | A correction |

## GitHub settings

Copier writes only files. To apply the branch rules of `docs/workflow.md` to a repository, run these commands one time:

```bash
gh api -X PATCH repos/ABox-labs/<repo> -f default_branch=dev -F delete_branch_on_merge=true
gh api -X POST repos/ABox-labs/<repo>/rulesets --input settings/dev.json
gh api -X POST repos/ABox-labs/<repo>/rulesets --input settings/main.json
```

New PRs then go to `dev`, because it is the default branch. The rulesets require the check `ci`, so both branches must have the `ci.yml` of this template first.
