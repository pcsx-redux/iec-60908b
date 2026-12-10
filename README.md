# iec-60908b

EDC/ECC for Red Book CD sectors: generation, verification, and correction.

```c
void compute_edcecc(uint8_t* sector);   /* edcecc.h - generate EDC + ECC P/Q for a 2352-byte sector */
int  check_edc(const uint8_t* sector);  /* correct.h - verify a sector's EDC */
int  check_ecc(const uint8_t* sector);  /* correct.h - verify a sector's ECC P/Q against its own bytes */
int  correct_sector(uint8_t* sector);   /* correct.h - repair a damaged sector using its ECC */
```

C, no dependencies, no build system. Drop the `.c` files into your own build.

Tests live in `tests/`, one self-contained program each, exiting 0 on success:

```sh
cc -std=c99 -Wall -I. tests/check_ecc.c correct.c edcecc.c tables.c -o check_ecc && ./check_ecc
```

## Where this came from

Written by Nicolas "Pixel" Noble and vendored in
[pcsx-redux](https://github.com/grumpycoders/pcsx-redux) as `third_party/iec-60908b`, where it
backs the CD-ROM image handling. Extracted here with `git subtree split`, so the commit history
and its authorship are the original ones; only this README is new. Generation dates from 2022 and
correction was added in 2026.

The trailing `b` is part of the upstream name and distinguishes this library from
[iec-60908](https://github.com/rixnobis/iec-60908), which documents the CD physical layer that
sits underneath these sectors. Different objects, one subject.

MIT, see `LICENSE`.
