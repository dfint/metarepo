---
name: extract-hardcoded-pot
description: Extract unfiltered (`_raw`) and filtered string dumps from the Steam Windows `Dwarf Fortress.exe` using `repos/df-translation-library`, save them to `repos/stringdumps`, and generate `hardcoded_steam.pot` in `repos/df-translation-toolkit`. Use when the user asks to extract hardcoded strings, update string dumps, or generate a `.pot` file for hardcoded strings.
---

# Extract Hardcoded Strings and Generate POT

Follow this procedure to extract executable string dumps from the Steam Windows build of Dwarf Fortress and generate `hardcoded_steam.pot`.

## Steps

1. Verify local game installation and repositories:
   - Read `game-installations.local.toml` to locate the `steam` installation path `<steam_path>`.
   - Verify that `<steam_path>/Dwarf Fortress.exe` exists (if Steam currently has the Linux build `dwarfort` installed, **pause and ask the user** to switch Steam to Windows/Proton and confirm once downloaded).
   - Ensure `repos/df-translation-library`, `repos/df-translation-toolkit`, and `repos/stringdumps` are cloned (clone any missing repo per `mise.toml` / `mise.extras.toml`).
   - Check `git -C <repo> status -sb` for `repos/df-translation-library`, `repos/df-translation-toolkit`, and `repos/stringdumps`. If any repo is dirty or on a non-main branch, ask the user before switching or updating.
2. Build `df_translation_cli` in developer `ReleaseFast` mode:
   ```bash
   mise -C repos/df-translation-library exec -- zig build -Ddev=true -Doptimize=ReleaseFast
   ```
3. Determine the Dwarf Fortress version `<M>_<m>` (e.g. `53_18`) and extract both the unfiltered (`_raw`) and filtered dumps into `repos/stringdumps/`:
   - Remove existing target files first, because `df_translation_cli` fails with `PathAlreadyExists` when the output file already exists:
   ```bash
   rm -f repos/stringdumps/stringdump_steam_<M>_<m>_raw.txt repos/stringdumps/stringdump_steam_<M>_<m>.txt
   ./repos/df-translation-library/zig-out/bin/df_translation_cli extract_executable_strings --source "<steam_path>/Dwarf Fortress.exe" --output repos/stringdumps/stringdump_steam_<M>_<m>_raw.txt --unfiltered
   ./repos/df-translation-library/zig-out/bin/df_translation_cli extract_executable_strings --source "<steam_path>/Dwarf Fortress.exe" --output repos/stringdumps/stringdump_steam_<M>_<m>.txt
   ```
   - Check line counts (`wc -l`) for both files and, when updating an existing version, summarize added/removed strings compared to the previous dump.
4. Generate `hardcoded_steam.pot` in `repos/df-translation-toolkit/` from the filtered dump:
   ```bash
   uv run --directory repos/df-translation-toolkit --project cli create_pot from_string_dump ../stringdumps/stringdump_steam_<M>_<m>.txt hardcoded_steam.pot
   ```
   - Check the resulting entry count with `grep -c '^msgid ' repos/df-translation-toolkit/hardcoded_steam.pot`.
   - Note that `*.pot` is gitignored in `repos/df-translation-toolkit`.
5. Ask the user for confirmation before committing and pushing the updated dump files in `repos/stringdumps` (`master`).
