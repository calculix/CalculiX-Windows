---
name: calculix-windows-release
description: Build, package, and review the Windows CalculiX repository, especially versioned MinGW releases, dependency notices, and release archives.
---

# CalculiX Windows Build and Release

Use this skill for build failures, release packaging, release archive reviews,
and maintenance of build or licensing documentation in this repository.
Treat repository files and current release artifacts as authoritative; verify
their current state instead of assuming historical details still apply.

## Repository map

- `src/build.sh`: builds third-party libraries, CCX, CGX, then populates
  `src/x64/install/`.
- `src/release.sh`: creates ZIP and 7z packages from the install directory,
  environment scripts, documentation, license texts, and selected MSYS
  utilities.
- `src/x64/patches/`: versioned upstream-source overlays and build files.
- `src/doc/README.txt`: end-user installation and usage instructions.
- `src/doc/BuildInstructions.txt`: developer build and package instructions.
- `src/doc/THIRD_PARTY_NOTICES.md`: package component inventory, notices, and
  known licensing/provenance caveats.
- `src/doc/SOURCE_CODE.md`: source locations for the 2.24.0 release.
- `src/doc/licenses/`: license and attribution texts copied into packages.
- `releases/`: committed binary release archives.

## Build and packaging constraints

- The supported 2.24 release toolchain is MinGW-w64 GCC/GFortran 4.8.2,
  Git for Windows 2.28.0 with MSYS runtime 3.1.6-340, Coreutils 8.32, and
  dos2unix 7.4.1. `release.sh` checks these versions and the installed build
  metadata before packaging.
- `./build.sh 2.24 2.24` runs cleanup first. It removes and recreates
  `src/x64/build/`, `src/x64/install/`, and `src/x64/output/`. Never run it
  without explicit user approval; preserve existing build artifacts.
- `release.sh` removes a prior temporary package directory and overwrites
  same-named ZIP/7z files. Do not execute it without explicit user approval.
- In CCX 2.24, run `date.pl` before compiling objects. It replaces the
  `ccx_compiletime` source reference with a literal timestamp; calling it
  after object compilation can leave an undefined reference at link time.
- Recipe lines in Makefiles must begin with literal tabs. Continuation
  indentation for variable values such as `LIBS` is not a recipe and follows
  nearby formatting.
- Check shell syntax with `bash -n src/build.sh` and
  `bash -n src/release.sh`. Test existing archives with `7z t <archive>`.
  Compare archive file lists with release-script copy steps and the installed
  payload. Do not claim a runtime build/test passed unless it was run.

## Release review checklist

1. Establish branch, commit, tag, and worktree state. Do not disturb
   untracked build artifacts or user changes.
2. Verify ZIP/7z integrity and expected package root/version naming.
3. Check all three executables, runtime DLLs, expected `utils/` files, README,
   setup scripts, manuals/examples, notices, and license directory.
4. Compare the package against `release.sh`, `build.sh`, and, when available,
   `src/x64/install/`. Explain intentional differences between releases;
   investigate missing runtime files rather than assuming they are harmless.
5. Check embedded build/package metadata against requested versions and
   pinned toolchain values.
6. Confirm `README.txt` points to `doc/SOURCE_CODE.md`, the source links use
   the intended immutable release tag, and that tag resolves to the release
   commit. Source-index links should identify dependencies and relevant
   repository patches/build scripts.
7. Report unresolved source provenance, dead or unpinned links, and license
   uncertainties separately from mechanical package correctness.

## Licensing and source notes

- Do not give a definitive legal-compliance opinion. Describe the evidence,
  package contents, and open questions; recommend qualified legal review when
  a conclusion is needed.
- The 2.24 package includes license texts/notices and a source index, not
  source archives. Verify the tag and source access before asserting links
  are usable. The source index currently assumes tag `2.24.0`; it is not
  automatically versioned by the release script.
- The historical 2.10 `OSS_NOTICE.pdf` includes a bConverged License
  Agreement permitting CCX and CGX redistribution/modification under GPL
  version 2 or later, and mentions source changes. Its separate restriction
  applies to the bConverged installer and named proprietary applications,
  not to the CCX/CGX-only package. The current bConverged Resources page also
  states CCX and CGX are GPL-redistributable. Keep this distinction factual;
  do not imply those proprietary items are included.
- `THIRD_PARTY_NOTICES.md` records unresolved questions around ARPACK 96
  license provenance and notification, the MinGW-w64 runtime's Cephes
  licensing comment, and the precise license metadata for the patched MSYS2
  runtime. Preserve these caveats unless verified new evidence resolves them.
- Some source links have historically been fragile: prefer HTTPS where
  available, use pinned revisions for package recipes, and test actual
  downloads (not only landing pages) when asked to validate links.

## Working style

- Read the current scripts, notices, package archive, and relevant patch
  files before proposing changes.
- Keep fixes surgical and update directly related documentation.
- Avoid cleaning, rebuilding, repackaging, committing, or pushing unless the
  user explicitly authorizes that action.
- Present review findings first, with severity and evidence; distinguish
  confirmed defects from risks and inconclusive checks.
