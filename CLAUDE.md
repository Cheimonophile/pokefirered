# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

A decompilation of Pokémon FireRed and LeafGreen (a "pret" project). The goal of the
non-modern build is **byte-matching**: the C/asm source compiles to a ROM that is
bit-for-bit identical to the original commercial cartridge. This constraint dominates how
code is written here — see "The matching constraint" below.

## Build & verify

The project has **no unit tests**. Correctness is verified by matching the original ROM.

```sh
# One-time toolchain setup (agbcc is the period-accurate compiler, required for matching).
# This repo keeps the agbcc clone in-tree at tools/agbcc/, so install with the ../../ target:
cd tools/agbcc && ./build.sh && ./install.sh ../../    # populates tools/agbcc/bin,include,lib
# (If you clone agbcc fresh elsewhere, the target is the path to this repo, e.g. ../pokefirered.)
# You also need the ARM GNU binutils on PATH (arm-none-eabi-as, arm-none-eabi-cpp), e.g. via devkitARM.
# Project build tools (in tools/) are built automatically by the Makefile on first run.

make -j$(nproc)                 # build pokefirered.gba (default: FireRed, rev0, non-modern)
make -j$(nproc) compare         # build AND verify the sha1 matches the original ROM
make -j$(nproc) leafgreen       # build a different version (see friendly targets in Makefile)
make compare_firered_rev1       # build + verify a specific version/revision
make modern                     # build with modern arm-none-eabi-gcc (does NOT byte-match)
make syms                       # generate the .sym symbol file
make tidy                       # remove build output and ROMs (keeps generated assets)
make clean                      # tidy + remove tools, generated sources, and converted assets
```

Versions are selected via `GAME_VERSION` (FIRERED/LEAFGREEN), `GAME_REVISION` (0/1/10,
where 10 = "switch" online re-release), `GAME_LANGUAGE`, and `MODERN` (0/1). The friendly
targets near the bottom of [Makefile](Makefile) wrap the common combinations. `compare`
checks against the `*.sha1` files in the repo root.

### Checking why a build doesn't match

- `compare.sh` — full hexdump diff of `pokefirered.gba` vs `baserom.gba`.
- `asmdiff.sh <start_addr> <length> [buildname]` — objdump diff of a byte range between the
  baserom and your build; the fastest way to localize a mismatch to a function.

## Architecture

GBA game, ARMv4T (Thumb). Code is being progressively decompiled from asm into C; anything
not yet decompiled lives as raw assembly.

### Source layout
- `src/*.c` — decompiled C game logic (~280 files). Roughly one file per subsystem:
  `battle_*` (battle engine — the largest cluster), `pokemon*`, `overworld.c`,
  `field_*` (overworld field), `party_menu.c`, `pokedex_screen.c`, link/multiplayer
  (`link_*`, `union_room.c`, `librfu_*`), and the minigames (`berry_crush.c`,
  `dodrio_berry_picking.c`, `pokemon_jump.c`).
- `src/data/` — large static data tables, included into `.c` files via `#include`.
- `asm/` — handwritten/undecompiled assembly still linked into the ROM.
- `data/` — assembly data: `maps/`, `layouts/`, `scripts/`, `text/`, `tilesets/`. Much of
  this is generated from JSON (see below).
- `include/` — headers. `include/gba/` is the hardware/BIOS layer; `include/constants/`
  holds gameplay constants. `constants/` (repo root) holds asm-side `.inc` constants.
- `graphics/`, `sound/` — raw assets (PNG, pal, wav, mid) converted at build time.
- `tools/` — host build tools, compiled before the ROM. Key ones: `preproc` (charmap +
  string/movement macros), `gbagfx` (image→GBA formats), `mapjson`/`jsonproc` (JSON→asm/C),
  `scaninc` (dependency scanning), `ramscrgen` (RAM symbol scripts), `mid2agb`/`wav2agb`.
- `ld_script*.ld`, `sym_*.txt` — linker scripts and fixed RAM symbol layouts. The non-modern
  link order is hand-maintained and is itself part of what makes the build match.

### Build pipeline (per C file)
The Makefile does NOT compile `.c` directly. Each source goes through:
`cpp` (preprocess includes) → `preproc` (apply `charmap.txt`, expand text/script macros) →
`agbcc` (period compiler, or modern `cc1`) → `as`. This is why `charmap.txt` matters: game
text in source is written in normal characters and remapped to the game's encoding by
`preproc`. The same chain handles `.s` data files (without the compiler step).

### Maps and scripts
Maps are authored as JSON (`data/maps/<MapName>/map.json`, `data/layouts/`). `mapjson`
generates the `.inc`/headers consumed by the assembler during `make generated` (run
automatically before the main build). Event scripts live in `data/scripts/` and
`data/maps/*/scripts.inc` using the script-command macros.

## The matching constraint

When editing C in a non-modern build, the output must still compile to identical bytes.
Practical implications:
- Small refactors (reordering statements, changing locals, "cleaner" idioms) routinely
  break matching because `agbcc`'s codegen is sensitive to source structure. After any
  change to decompiled C, run `make compare` and use `asmdiff.sh` to confirm you still match.
- Known original-game bugs are preserved deliberately. Fixes are gated behind the `BUGFIX`
  / `UBFIX` preprocessor defines (`UBFIX` is auto-defined for `MODERN` builds). See
  [docs/bugs_and_glitches.md](docs/bugs_and_glitches.md). Do not "fix" buggy-looking code
  inline without a guard.
- `MODERN=1` builds intentionally do not match; they exist for tooling, warnings, and
  faster iteration, not for producing a release ROM.

## Conventions

- This repo shares structure and style with other pret decomps (pokeemerald especially);
  patterns, naming, and helpers often transfer directly.
- `KEEP_TEMPS=1` preserves intermediate `.i`/`.s` files under `build/` for inspecting
  exactly what the compiler saw. `NODEP=1` skips dependency scanning for faster partial builds.
