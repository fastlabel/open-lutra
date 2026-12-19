---
name: create-release-prepare-pr
description: Prepare an OpenLUTRA release. Summarizes what changed since the latest release tag, suggests the next version, and after the user picks one, bumps the version everywhere and opens a "release vX.Y.Z" pull request.
disable-model-invocation: true
---

# Prepare a release PR

The flow has two stops for the human:

1. Claude summarizes the unreleased changes and suggests the next version.
2. **The user decides the version.** Do not change any file before they do.
3. Claude bumps the version, regenerates the API types and opens the PR.

Tagging and publishing the GitHub release happen after the merge and are done by the user, not by this skill.

## Step 1: Find the unreleased changes

1. Run `git fetch origin --tags`. Stop and tell the user if the working tree has uncommitted changes.
2. Get the latest release tag with `git tag --list 'v*' --sort=-v:refname | head -1`. Read the current version from `backend/pyproject.toml`. If the two don't match, say so: a release PR may be merged but still untagged.
3. List the commits with `git log --oneline <tag>..origin/main`. Leave out `chore(deps)` commits, which are Renovate dependency updates, but report how many there were. Mention a dependency update by name only if it is a `[security]` one.
4. Group the rest by Conventional Commit type: `feat`, `fix`, and everything else (`docs`, `ci`, `chore`, `refactor`, ...). Some titles are in Japanese; summarize them in the user's language. For any commit that might break something, read its PR with `gh pr view <number>`. Look for breaking changes such as an API schema change, recording config / YAML format changes, a changed `recording_meta.json` layout, or new required env vars.

## Step 2: Suggest the next version

The project follows SemVer `0.y.z` (see "Release status" in `README.md`):

- **Minor** (`0.y+1.0`): any new feature or any breaking change.
- **Patch** (`0.y.z+1`): only fixes, dependency or security updates, docs, or CI.
- **Nothing to release**: only `chore(deps)`, `ci` or `docs` commits. Say that a release may not be needed, but let the user decide.

Show the user a short summary: the changes grouped as above with PR numbers, then your recommendation and why. Then ask with `AskUserQuestion`. Put the recommended version first, marked "(Recommended)", and offer the other bump as the second option. The user can type any other version.

## Step 3: Bump the version

Use the version the user chose, without the `v` prefix, as `X.Y.Z`. The old version is `OLD`.

1. Create the branch from the latest main: `git switch -c release-vX.Y.Z origin/main --no-track`.
2. Replace `OLD` with `X.Y.Z` in exactly these places. Use `grep -n` to find each line first; don't rely on line numbers.
   - `README.md`: the `currently **vOLD**` sentence in "Release status"
   - `backend/app/main.py`: `version="OLD"` in the FastAPI app
   - `backend/pyproject.toml`: `version = "OLD"` under `[project]`
   - `backend/uv.lock`: the `version` line of the `name = "open-lutra"` package entry only. Other packages may share the same version string.
   - `frontend/package.json`: `"version"`
3. Run `cd backend && uv lock --check`. It must pass without changing anything else in the lockfile.
4. Run `cd frontend && pnpm install --frozen-lockfile`, then `make generate` from the repo root.
   - `make generate` deletes `frontend/src/api/generated` before running orval. If it fails, restore the folder with `git checkout -- frontend/src/api/generated` before retrying.
   - If nodenv says the version in `.node-version` is not installed, don't install Node. Check `nodenv versions`, then rerun both commands with `NODENV_VERSION=<installed version with the same major>` set for that command only. Tell the user you did this.
5. Check the diff:
   - `git diff --stat` shows only the five files above, plus `frontend/openapi.json` and the files under `frontend/src/api/generated/`.
   - In the generated files, the only changed lines are ` * OpenAPI spec version: X.Y.Z`. Check with `git diff frontend/src/api/generated | grep '^[+-][^+-]' | sort | uniq -c`.
   - If anything else changed, stop and report it instead of committing.

Don't edit `CHANGELOG.md`. Release PRs since v0.2.0 haven't updated it; release notes go in the GitHub release.

## Step 4: Open the PR

The user asked for this PR by running the skill, so commit, push and open it without asking again.

1. Commit with the message below. Add the commit attribution trailer if the session gives one.

   ```
   release vX.Y.Z

   Bump the project version from OLD to X.Y.Z and regenerate the
   OpenAPI spec and orval output so they carry the new version header.
   ```

2. Run `git push -u origin release-vX.Y.Z`.
3. Run `gh pr create --base main --title "release vX.Y.Z"` with this body. Add the PR attribution line if the session gives one.

   ```markdown
   ## Summary

   Bump the project version from OLD to X.Y.Z.

   - `README.md` (Release status), `backend/app/main.py`, `backend/pyproject.toml`, `backend/uv.lock` (`open-lutra` entry only), `frontend/package.json`
   - `frontend/openapi.json` and `frontend/src/api/generated/**` regenerated via `make generate` (only the spec version header changes)
   ```

4. Give the user the PR URL, what changed, and any workaround you used, such as `NODENV_VERSION`. Remind them that after the merge they need to create the `vX.Y.Z` tag on the merge commit and publish the GitHub release. The change summary from step 2 can be the starting point for the release notes.
