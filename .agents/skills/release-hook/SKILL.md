---
name: release-hook
description: Release a new version of `repos/df-steam-hook-rs` by updating `main`, bumping `version` in `Cargo.toml` and `Cargo.lock`, running formatting checks, pushing, and triggering `release.yml`. Use when the user asks to release `df-steam-hook-rs` or `hook` or bump its version and create a release.
---

# Release `df-steam-hook-rs`

Follow this procedure when releasing a new version of `repos/df-steam-hook-rs`.

## Steps

1. Check repository state:
   - Run `git -C repos/df-steam-hook-rs status -sb`.
   - If there are uncommitted changes, stop and ask the user how to proceed.
2. Switch to `main` and update:
   ```bash
   git -C repos/df-steam-hook-rs checkout main && git -C repos/df-steam-hook-rs pull --ff-only
   ```
3. Update the version:
   - Read the current `version` under `[package]` in `repos/df-steam-hook-rs/Cargo.toml`.
   - If the user did not specify the target version `<X.Y.Z>`, show the current version and ask what the new version should be before editing.
   - Update `version = "<X.Y.Z>"` in `repos/df-steam-hook-rs/Cargo.toml`.
   - Update `version = "<X.Y.Z>"` for `name = "dfint_hook"` in `repos/df-steam-hook-rs/Cargo.lock`.
4. Run formatting and available checks:
   ```bash
   cargo fmt --manifest-path repos/df-steam-hook-rs/Cargo.toml -- --check
   ```
   - Also run `cargo test` if the system dependencies for the host target are available; stop and report if any check fails.
5. Commit and push:
   - Verify with `git -C repos/df-steam-hook-rs status -sb` and `git -C repos/df-steam-hook-rs diff` that only `Cargo.toml` and `Cargo.lock` changed.
   - Commit the changes:
     ```bash
     git -C repos/df-steam-hook-rs add Cargo.toml Cargo.lock && git -C repos/df-steam-hook-rs commit -m "Bump version to <X.Y.Z>"
     ```
   - Follow the workspace review policy before pushing to `origin/main` (unless the user explicitly requested pushing without review), then run:
     ```bash
     git -C repos/df-steam-hook-rs push origin main
     ```
6. Trigger the release workflow:
   ```bash
   gh workflow run release.yml --repo dfint/df-steam-hook-rs --ref main
   ```
7. Report the commit hash and workflow run URL to the user. Remind the user that `release.yml` creates a **draft** release (`draft: true`), which must be published on GitHub before running `update-hook-manifest`.
