# statimg — VSFS consistency checker

`statimg` is a read-only C utility for inspecting disk images in the CSC 139 VSFS course format. It lists directory entries and cross-checks inode link counts, block references, and allocation bitmaps to report inconsistencies.

## Build and run

Use GCC and Make on Linux or Ubuntu under WSL.

```sh
make
./statimg test_imgs/clean.img
./statimg test_imgs/cycle.img
```

A clean image exits with status 0. A corruption diagnostic exits with status 1. The cycle fixture produces:

```text
ERROR dir_cycle path=/docs/loop inode=0
STATUS corrupt errors=1
```

Run `make test` for the course fixture suite. The Makefile intentionally allows nonzero exits on corrupt fixtures, so inspect the error messages. Run `make test-valgrind` with Valgrind installed to check the clean-image run for leaks. The two additional fixtures can be run directly:

```sh
./statimg test_imgs/cycle.img
./statimg test_imgs/bad_magic.img
```

## Implementation and attribution

Saihaj Padda completed the scaffold routines for superblock validation, block-pointer checking and output, directory traversal, and inode and block consistency checks in `statimg.c`. The CSC 139 instructor provided the starter `statimg.c` (including its command-line driver and block-reading helper), `vsfs.h`, the Makefile, and the test images. The instructor permits publication of the course materials for the portfolio.

The checker is specific to the supplied VSFS format and only reports inconsistencies.
