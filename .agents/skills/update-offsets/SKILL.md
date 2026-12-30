---
name: update-offsets
description: Download a new Dwarf Fortress release (Windows and Linux) from `bay12games.com/dwarves/`, unpack it into the local game installations directory, register paths in `game-installations.local.toml`, run `search_offsets` on `other` and `steam` builds (pausing to let the user switch Steam between Linux and Windows), and commit and push the 4 offset files to `repos/update-data`. Use when the user asks to update offsets for a new Dwarf Fortress version or download a new DF release and generate offsets.
---

# Update Offsets for a New Dwarf Fortress Version

Follow this procedure when a new Dwarf Fortress version `<M>.<m>` (for example, `53.18`) is released.

## Steps

1. Inspect local paths in `game-installations.local.toml`:
   - Identify the `steam` installation path and check where existing `other` installations are stored (for example, a common parent directory like `../game` or `~/Games`).
   - If the target directory for the new `other` builds is not clear from `game-installations.local.toml` or the user's prompt, ask the user where to download and unpack them.
2. Determine the target version `<M>.<m>` and download archives from `https://www.bay12games.com/dwarves/`:
   - Fetch the download links (`df_<M>_<m>_win.zip` and `df_<M>_<m>_linux.tar.bz2`) if the version is not specified.
   - Download both archives into the chosen installations directory `<games_dir>`, unpack them into `<games_dir>/df_<M>_<m>_win` and `<games_dir>/df_<M>_<m>_linux` (note: archives contain flat files without a top-level folder, so create target directories first), and remove the archives after extraction.
   - Add the two new `[[installation]]` entries (`platform = "linux64"` and `platform = "win64"`, `channel = "other"`) at the top of the `other` entries in `game-installations.local.toml`.
3. Ensure `repos/search_offsets` is ready:
   - If missing, clone `https://github.com/dfint/search_offsets.git` into `repos/search_offsets` (per `mise.extras.toml`) and run `uv sync` in `repos/search_offsets`.
4. Run offset search on both `other` builds:
   ```bash
   cd repos/search_offsets && uv run search path="<games_dir>/df_<M>_<m>_linux" && uv run search path="<games_dir>/df_<M>_<m>_win"
   ```
   - Verify that `offsets_<M>.<m>_other_linux64.toml` and `offsets_<M>.<m>_other_win64.toml` are created.
5. Run offset search on both Steam builds (Linux and Windows):
   - Check the Steam directory to see which executable is currently installed (`dwarfort` for Linux or `Dwarf Fortress.exe` for Windows) and verify its version.
   - Run `uv run search path="<steam_path>"` in `repos/search_offsets` for the currently installed platform.
   - **Pause and ask the user** to switch Steam to the other platform (enable or disable Proton in Steam properties) and confirm once the download finishes.
   - After the user confirms, verify the other executable is now present in `<steam_path>`, and run `uv run search path="<steam_path>"` again.
   - Verify that all 4 files (`offsets_<M>.<m>_other_linux64.toml`, `offsets_<M>.<m>_other_win64.toml`, `offsets_<M>.<m>_steam_linux64.toml`, `offsets_<M>.<m>_steam_win64.toml`) exist in `repos/search_offsets/`.
6. Prepare `repos/update-data`:
   - Check `git -C repos/update-data status -sb`. If there are uncommitted changes, stop and ask the user how to proceed.
   - Switch to `main` and update:
     ```bash
     git -C repos/update-data checkout main && git -C repos/update-data pull --ff-only
     ```
7. Copy the 4 offset files into `repos/update-data/store/offsets/` (dropping the `offsets_` prefix):
   ```bash
   cp repos/search_offsets/offsets_<M>.<m>_other_linux64.toml repos/update-data/store/offsets/<M>.<m>_other_linux64.toml
   cp repos/search_offsets/offsets_<M>.<m>_other_win64.toml repos/update-data/store/offsets/<M>.<m>_other_win64.toml
   cp repos/search_offsets/offsets_<M>.<m>_steam_linux64.toml repos/update-data/store/offsets/<M>.<m>_steam_linux64.toml
   cp repos/search_offsets/offsets_<M>.<m>_steam_win64.toml repos/update-data/store/offsets/<M>.<m>_steam_win64.toml
   ```
8. Commit only the 4 offset files and push to `origin/main`:
   ```bash
   git -C repos/update-data add store/offsets/<M>.<m>_other_linux64.toml store/offsets/<M>.<m>_other_win64.toml store/offsets/<M>.<m>_steam_linux64.toml store/offsets/<M>.<m>_steam_win64.toml && git -C repos/update-data commit -m "Add offsets for DF <M>.<m>" && git -C repos/update-data push origin main
   ```
9. Report the created offset files, checksums, and commit hash to the user.
