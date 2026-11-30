# Source Code

This Windows binary package does not contain source archives. The source
locations below correspond to the versions and build changes used for the
CalculiX 2.24.0 package. The repository links use the `2.24.0` tag and become
available when that release tag is published.

## CalculiX and Windows build changes

- [CalculiX Windows repository at tag 2.24.0](https://github.com/guardino/CalculiX/tree/2.24.0)
- [Download the repository source archive for tag 2.24.0](https://github.com/guardino/CalculiX/archive/refs/tags/2.24.0.zip)
- [CCX 2.24 upstream source archive](http://www.dhondt.de/ccx_2.24.src.tar.bz2)
- [CGX 2.24 upstream source archive](http://www.dhondt.de/cgx_2.24.all.tar.bz2)
- The tag contains the Windows patches, build scripts, and release scripts under
  [`src/x64/patches`](https://github.com/guardino/CalculiX/tree/2.24.0/src/x64/patches)
  and [`src`](https://github.com/guardino/CalculiX/tree/2.24.0/src).

## Libraries and utilities

- [Reference-LAPACK, BLAS, and LAPACKE 3.12.1](https://github.com/Reference-LAPACK/lapack/archive/refs/tags/v3.12.1.tar.gz)
- [ARPACK 96 source](http://www.caam.rice.edu/software/ARPACK/SRC/arpack96.tar.gz)
  and [upstream patch archive](http://www.caam.rice.edu/software/ARPACK/SRC/patch.tar.gz);
  Windows build changes are in the repository tag.
- [SPOOLES 2.2 source](http://netlib.sandia.gov/linalg/spooles/spooles.2.2.tgz);
  Windows build changes are in the repository tag.
- [Pthreads-win32 2.9.1 source](https://sourceware.org/pub/pthreads-win32/pthreads-w32-2-9-1-release.zip);
  the `sched.h` overlay is in the repository tag.
- [GLUT 3.7.6 source archive](https://www.ece.lsu.edu/xinli/OpenGL/glut-3.7.6-src-32and64.zip).
- [GNU Coreutils 8.32 source](https://ftp.gnu.org/gnu/coreutils/coreutils-8.32.tar.xz);
  see the pinned [MSYS2 build recipe](https://github.com/msys2/MSYS2-packages/blob/371a46498f5be2428994eb1b93760e61aec714f7/coreutils/PKGBUILD)
  and [compatibility patch](https://github.com/msys2/MSYS2-packages/blob/371a46498f5be2428994eb1b93760e61aec714f7/coreutils/001-coreutils-8.30.patch).
- [GCC 4.8.2 source](https://ftp.gnu.org/gnu/gcc/gcc-4.8.2/gcc-4.8.2.tar.bz2)
  and the [MinGW-w64 project source](https://sourceforge.net/projects/mingw-w64/files/).
- [MSYS runtime source tag](https://sourceware.org/git/?p=newlib-cygwin.git;a=tree;hb=cygwin-3_1_6-release)
  and its [pinned MSYS2 build recipe](https://github.com/msys2/MSYS2-packages/tree/63bc219cc8e08fd94aa5663026c896bdfa39214e/msys2-runtime).
- [GNU libiconv source](https://ftp.gnu.org/gnu/libiconv/) and
  [GNU gettext source](https://ftp.gnu.org/gnu/gettext/).
- The [pinned dos2unix 7.4.1 package recipe](https://github.com/msys2/MSYS2-packages/tree/2d2e57044ea71f2ad372f851ba89633a46e979cc/dos2unix)
  identifies its upstream source archive and checksum.

The package's `doc/THIRD_PARTY_NOTICES.md` and `doc/licenses/` directory
identify the applicable notices and licenses. Some bundled runtime package
revisions are not independently recorded in the build metadata; see the
notices for provenance and licensing caveats.
