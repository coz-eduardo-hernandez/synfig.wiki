## Goals
### Simplify
* Build all with a single command line
* Single pipeline
* Non-recursive
* Automated full packaging
* Minimal symbol export
### Maintain flexibility
* Allow separating the building of the ETL, Core and Studio
* Allow separating 'clean', 'configure', 'make' steps
* Clear separation between required vs optional, and library vs program dependencies
### Facilitate development
* The mode when building with debug symbols should be verbose by default? V=1 for autotools or VERBOSE=1 for CMake
* Allow installation of multiple versions on the same machine, but give the option to uninstall older versions. Also allow debug and 'production' builds on the same machine
### First class support
* All supported platforms have the same features
### Document well
* Well documented
### Others?
* There are scripts for building Docker files, not sure how changes would impact those
* It seems FreeBSD, DragonFlyBSD, NetBSD and OpenBSD are also supported?

## Limitations
* I can't help with the Mac builds

## About the current autotools process
* the autotools debug file copies the build.conf file (if the user created one) to the build dir, so far it only supports multithreads for make?
* using namespace std is the cause of breakable when building with the autotools... therefore a coding style guide is needed
* Synfig uses scripts to 'prepare the environment'. I don't like how it's recommended to run those scripts without looking at what's going on; additionally it seems excessive for devs to support unlimited different configurations when it would be painless for users to adjust the building/install process. The only reason to do this is automatic deployment... and for those a simple script that just copies the behavior explained in the docs can be provided. Maybe Docker? Docker uses a Dockerfile to build a Docker Image, which is placed in a Docker container.

In the docs
* 1-setup-linux-native.sh
* 1-setup-osx-brew.sh
* 1-setup-windows-msys2.sh

Other files
* 1-install-vcpkg.bat (2 lines)
* 1-setup-nix.sh (4 years old)

For the second step, Synfig has a general cmake script, another for msys2 cmake, 1 for autotools debug, and 1 for autotools 'production'. Both run autobuild/build.sh . Then comes the typical configure & make steps.

At this stage you already pass all|etl|core|studio, and full|clean|configure|make .
Autoconf and automake, and the generated makefile.in and configure should be shipped with the source.
The developer runs configure which generates a makefile, and make.


## About the current Cmake/ninja process
* There are a bunch of open issues with the build system at https://github.com/synfig/synfig/issues?page=1&q=is%3Aissue+is%3Aopen+cmake
* There are also a bunch of pull requests at https://github.com/synfig/synfig/pulls?q=is%3Apr+is%3Aopen+cmake
* png export on cmake breaks when target is png or magick++, not imagemagick
* ninja -v does not write output for some reason on MSYS2

## Recommendations I've found
* Don't write plain Makefiles
* Visual Studio C++ support is poor currently. Maybe it's not worth to have CMake for that reason?
* Recursive building is bad ( https://accu.org/journals/overload/14/71/miller_2004/ ). Build at the top with 1 or more files instead.
* If you use CMake, the newest version you should use is the one in Debian stable (3.18.3 rn)
* A good thing about CMake is that it supports ninja
* CMake was built from the beginning for C++ support
* If you use CMake, learn the newer not terrible ways to use it
* Autotools is better for low level software; it is more compatible with other systems, has fewer requirements, and allows tweaking very fine details better
* People are requesting VS support, see https://forums.synfig.org/t/how-to-generate-visual-studio-2017-project-file-with-vcpkg/11591
* Autotools tests for features, not versions
* VS studio now has Makefile support
* Autotools make it easy to override it's behavior, cmake doesn't


