## Legend
* +: should definitely be top level
* ?: needs deeper checking to know if it should be
* =: should be removed later
* -: should be removed now
* A: create
* <: move to dir

Current files in the top level directory:

* .github/ +
* .tx/ + Transifex project https://developers.transifex.com/docs/using-the-client 
* .vscode/ ? usually shouldn't be top-level, but there may be configurations that should be shared
* ETL/ +
* autobuild/ = If I plan to use only CMake, this folder is useless
* bugs/ -
* cmake/ +
* packaging/
* perf/scripts/
* snap/
* synfig-core/ +
* synfig-docs/
* synfig-osx/launcher/
* synfig-studio/ +
* tools/ A
* vcpkg-ports/
* .gitignore +
* .travis.yml
* .valgrind
* 1-install-vcpkg.bat < tools
* 1-setup-linux-native.sh < tools
* 1-setup-nix.sh < tools
* 1-setup-osx-brew.sh < tools
* 1-setup-windows-msys2.sh < tools
* 2-build-cmake.sh < tools
* 2-build-debug.sh < tools
* 2-build-msys-cmake.sh < tools
* 2-build-production.sh < tools
* 3-package-osx-dmg.sh < tools
* CMakeLists.txt +
* ChangeLog-development.md
* ChangeLog-generate.sh < tools
* ChangeLog-split.sh < tools
* ChangeLog.last_id
* ChangeLog.md
* LICENSE +
* PACKAGING.md
* README.md +
* appveyor.yml
* build.conf.sample
* travis.sh < tools
* vcpkg.json
* version-bump.sh < tools
* version-release.sh < tools