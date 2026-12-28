---
name: update-hook-manifest
description: Download released `df-steam-hook-rs` binaries into `repos/update-data/store/libs/hook/<X.Y.Z>/`, update `automation/hook_manifest_add.toml`, `metadata/hook_v2.json`, and `metadata/hook_v3.json`, recalculate checksums locally with `hook_manifest_update.py`, and commit and push to `main`. Use when the user asks to update the hook manifest or `update-data` after a `df-steam-hook-rs` release.
---

# Update Hook Manifest in `update-data`

Follow this procedure after a new `df-steam-hook-rs` release is published on GitHub.

## Steps

1. Check repository state:
   - Run `git -C repos/update-data status -sb`.
   - If there are uncommitted changes, stop and ask the user how to proceed.
2. Switch to `main` and update:
   ```bash
   git -C repos/update-data checkout main && git -C repos/update-data pull --ff-only
   ```
3. Determine the target version `<X.Y.Z>`:
   - If not specified by the user, get the latest release of `dfint/df-steam-hook-rs`:
     ```bash
     gh release view --repo dfint/df-steam-hook-rs --json tagName,isDraft
     ```
   - If `isDraft` is `true` or no published release exists, stop and report it to the user.
4. Download the release binaries into `repos/update-data/store/libs/hook/<X.Y.Z>/`:
   ```bash
   gh release download <X.Y.Z> --repo dfint/df-steam-hook-rs --dir repos/update-data/store/libs/hook/<X.Y.Z>
   ```
5. Update `repos/update-data/automation/hook_manifest_add.toml`:
   - Set `[win64]` `lib = "<X.Y.Z>/hook_<X.Y.Z>.dll"` and `[linux64]` `lib = "<X.Y.Z>/hook_<X.Y.Z>.so"`.
6. Update `repos/update-data/metadata/hook_v2.json` and `repos/update-data/metadata/hook_v3.json`:
   - Update the `lib` field for the target entries from the previous hook version to `<X.Y.Z>/hook_<X.Y.Z>.{dll,so}` while keeping `https://dfint.github.io/update-data/...` prefixes in `hook_v2.json` and `/update-data/...` relative paths in `hook_v3.json`.
7. Recalculate checksums locally and run tests:
   ```bash
   repos/update-data/automation/.venv/bin/python repos/update-data/automation/hook_manifest_update.py
   repos/update-data/automation/.venv/bin/python -m pytest repos/update-data/automation/
   ```
   - `hook_manifest_update.py` reads local repository files directly, so all binaries and manifest changes can be pushed in a single commit without waiting for `Deploy` first.
8. Verify changes and push to `origin/main`:
   - Inspect `git -C repos/update-data status -sb` and `git -C repos/update-data diff --stat`.
   - Commit and push:
     ```bash
     git -C repos/update-data add store/libs/hook/<X.Y.Z> automation/hook_manifest_add.toml metadata/hook_v2.json metadata/hook_v3.json && git -C repos/update-data commit -m "Update hook manifests to <X.Y.Z>" && git -C repos/update-data push origin main
     ```
   - Pushing to `main` triggers `.github/workflows/update-hook-manifest.yml` and then `.github/workflows/deploy.yml` on GitHub Actions.
9. Report the commit hash and workflow status/URL to the user.
