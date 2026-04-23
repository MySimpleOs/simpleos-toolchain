# simpleos-toolchain

Part of the [SimpleOS](https://github.com/MySimpleOs/simpleos) project.

## Role

A purpose-built cross-compiler — GNU binutils + GCC — targeting
**`x86_64-elf`**. Used to build the SimpleOS kernel, libc, and userland.
A host compiler cannot safely produce freestanding ELF images for SimpleOS,
so we bootstrap our own.

## Layout

```
toolchain/
├── versions.env   pinned binutils/gcc versions (tracked)
├── README.md      this file
├── LICENSE
├── out/           install prefix: bin/, lib/, ...   [gitignored]
├── cache/         downloaded tarballs                [gitignored]
└── build/         out-of-tree build trees            [gitignored]
```

The heavy directories (`out/`, `cache/`, `build/`) are build artifacts and
are not checked in.

## Building

From the repo root:

```bash
make toolchain
# or
scripts/build-toolchain.sh
```

Expect **30–60 minutes** of wall time and **~10 GB** of disk during the
build (shrinks to ~500 MB once `build/` is removed).

Put the resulting toolchain on your `PATH`:

```bash
source scripts/env.sh
x86_64-elf-gcc --version
x86_64-elf-ld --version
```

## Host requirements

Debian/Ubuntu:

```bash
sudo apt-get install -y build-essential bison flex texinfo gettext \
    libgmp-dev libmpfr-dev libmpc-dev libisl-dev \
    wget xz-utils ca-certificates
```

Fedora:

```bash
sudo dnf install -y gcc-c++ make bison flex texinfo gettext-devel \
    gmp-devel mpfr-devel libmpc-devel isl-devel \
    wget xz
```

GCC's `contrib/download_prerequisites` fetches the gmp/mpfr/mpc/isl sources
it needs, so those `-devel` packages are only used to bootstrap GCC's own
build tools.

## Version pins

Edit `versions.env` and re-run `make toolchain`. The build is re-entrant —
finished stages are marker-skipped — so a version bump re-runs only what
changed. For a full wipe:

```bash
make distclean && make toolchain
```

Optional SHA-256 pins in `versions.env` enable reproducible downloads.
Leave them empty to accept upstream; the script prints the observed hash
so you can pin it afterwards.

## What the build produces

- `toolchain/out/bin/x86_64-elf-{gcc,g++,ld,as,ar,objcopy,objdump,readelf,...}`
- `toolchain/out/lib/gcc/x86_64-elf/…/libgcc.a`

No C standard library and no C++ runtime — the kernel is freestanding and
`libc/` is provided by this project (Faz 8+).
