---
name: extract-external-pot
description: Generate `.pot` translation template files (`objects.pot`, `text_set.pot`, `lua.pot`, `speech.pot`) for Dwarf Fortress external data files (`data/vanilla`, `data/**/*.lua`, `data/speech`) using `repos/df-translation-toolkit`. Use when the user asks to generate `.pot` files for external files, raws, vanilla text, Lua scripts, or speech files.
---

# Generate POT Files for External Files

Follow this procedure to generate `.pot` templates from a Dwarf Fortress installation using `repos/df-translation-toolkit`.

## Steps

1. Locate the game installation and ensure `repos/df-translation-toolkit` is ready:
   - Read `game-installations.local.toml` to select `<game_path>` (usually the `steam` or latest `other` installation; external data files are identical across Windows/Linux of the same Dwarf Fortress version).
   - If `repos/df-translation-toolkit` is missing, clone it per `mise.toml` and run `uv sync` in `repos/df-translation-toolkit`.
2. Choose the output directory `<out_dir>` (for example, `repos/df-translation-toolkit/pot_files/` or a directory requested by the user) and create it if it does not exist (`mkdir -p <out_dir>`).
3. Run the `df-translation-toolkit` CLI `create_pot` subcommands from the workspace root:
   - **Vanilla raw objects and text sets** (`objects.pot` and `text_set.pot`):
     ```bash
     uv run --directory repos/df-translation-toolkit --project cli create_pot from_steam_text "<game_path>/data/vanilla" "<out_dir>"
     ```
   - **Lua scripts** (`lua.pot`, scans `<game_path>/data` recursively for `*.lua`, skipping `language.lua` and `generators.lua`):
     ```bash
     uv run --directory repos/df-translation-toolkit --project cli create_pot from_lua "<game_path>" "<out_dir>/lua.pot"
     ```
   - **Speech files** (`speech.pot`, scans `<game_path>/data/speech/*.txt`):
     ```bash
     uv run --directory repos/df-translation-toolkit --project cli create_pot from_speech "<game_path>/data/speech" "<out_dir>/speech.pot"
     ```
   - Pass `--source-encoding <enc>` to `from_steam_text` or `from_lua` if the source files are not `cp437`.
4. Verify the generated `.pot` files and report their paths and `msgid` counts (`grep -c '^msgid ' "<out_dir>"/*.pot`). Note that `*.pot` files inside `repos/df-translation-toolkit` are gitignored.
