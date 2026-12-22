# Changes from upstream

This is the Asciiverse packaging of Dungeon Crawl Stone Soup (DCSS), the
open-source roguelike by Linley Henzell (Linley's Dungeon Crawl, 1997) and
the Stone Soup team since 2006, GPL-2.0-or-later (see LICENSE). Upstream is
[crawl/crawl](https://github.com/crawl/crawl), remote `upstream`; branch
`asciiverse` started at its tag `0.34.1` (2026-03-15) and carries our
commits on top; built from tag `0.35.0` (2026-12-03), merged on
2026-12-06.

Only the console (ncurses) game is built: no tiles, no webtiles. The source
is `crawl-ref/source`; Lua, SQLite and zlib are crawl's own bundled copies
(the `crawl-ref/source/contrib` submodules), built as static libraries by
its Makefile.

## Code

- Player files in the XDG data folder (`initfile.cc`). With no `CRAWL_DIR`
  set, crawl's own folder is `$XDG_DATA_HOME/crawl`, else
  `~/.local/share/crawl`, on Linux and macOS alike (upstream: `~/.crawl`
  in installed and AppImage builds, the current folder in a portable
  build, `~/Library/Application Support/Dungeon Crawl Stone Soup` on
  macOS). Saves, scores, the logfile, level and text caches
  (`saves/`), morgue files (`morgue/`), `init.txt` and `macro.txt` all go
  there; macros used to go to `~/.crawl`. An existing `~/.crawlrc` or
  `~/.crawl/init.txt` is still read when the data folder has no
  `init.txt`. `CRAWL_DIR`, `-dir` and `-rc` work as before.
- Read-only data beside the binary or in `../share/crawl` (`files.cc`).
  The build has no `DATA_DIR_PATH` (upstream's portable layout), so crawl
  looks for `dat/`, `docs/` and `settings/` next to its binary, as in an
  av install; the added `../share/crawl/` lets `/usr/bin/crawl` from the
  system packages find `/usr/share/crawl`.
- macOS: the binary's own path comes from `_NSGetExecutablePath` and
  `realpath` (`initfile.cc`). The Unix branch looked in `/proc/self/exe`,
  which macOS lacks, and then used `argv[0]`, which is a bare name or a
  symlink when crawl is started from `PATH` (av links `~/.local/bin/crawl`
  into its install folder), so the data beside it was not found.
- musl: no backtraces in crash reports on Linux without glibc (`crash.cc`),
  since musl has no `execinfo.h`.
- Windows: the player's files go to `%APPDATA%\crawl` (`initfile.cc`),
  not the folder crawl is started in, which av sets to the install
  folder that an update replaces. `CRAWL_DIR`, `-dir` and `-rc` work as
  before. (Since v0.35.0-av.2.)

## Packaging (new files)

- `asciiverse/build.sh`: static Linux build in Alpine (musl, ncursesw
  static), macOS builds per architecture with the system ncurses and
  upstream's `MAC_TARGET`, and Windows x64 and ARM64 (since
  v0.35.0-av.2) cross-compiled on Linux with `CROSSHOST`, as upstream's
  CI builds its Windows console edition: `x86_64-w64-mingw32` from
  MinGW-w64, `aarch64-w64-mingw32` from llvm-mingw (release 20261202,
  pinned by checksum in the workflow), crawl's bundled Lua, SQLite, zlib
  and PCRE, drawing through the Windows console (`libw32c.cc`), no curses;
  all leave `out/crawl` with the binary (`crawl.exe` on Windows) and
  `dat/`, `docs/` and `settings/` (upstream's `install-data`). The version
  string comes from `util/release_ver`, written by the script, because our
  tags are not upstream's and CI clones are shallow.
- `asciiverse/nfpm.yaml`: .deb, .rpm, .apk and Arch packages; the binary
  in `/usr/bin`, data in `/usr/share/crawl`, the man page, no menu entry.
- `asciiverse/record-preview.py` and `asciiverse/crawl.cast`: the catalog
  preview, a Minotaur Fighter on seed 7 exploring and fighting on D:1.
- `.github/workflows/release.yml`: builds all of it on a tag; both macOS
  architectures on the Intel runner (the arm64 ones were often not
  available).

## Removed

- `.github/workflows/ci.yml`, upstream's CI: dozens of jobs on every push
  (lint, many Linux, macOS and Windows builds, release uploads), which do
  not belong in this repo. Its console builds were the model for ours:
  the Linux AppImage and macOS `mac-app-console` jobs use the same
  Makefile, with the bundled contribs on macOS.

## Not built

- Tiles and webtiles.

## Ours

- **How to play it, at the top of README.md.** A short note on installing and
  starting it with av, or from a release archive; the original text follows
  unchanged.
