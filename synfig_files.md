## Legend
* +: stay in the top level directory
* -: move to dir 'old', review then remove
* A: create
* <: move to dir

Current files in the top level directory:

* .github/ (GitHub-related files) +
* .tx/ (Transifex project files) + 
* .vscode/ (Visual Studio Code files) < build
* ETL/ (ETL source files) +
* autobuild/ (autotools build files) < build
* bugs/ (old bug management files) -
* build/ (new build / dist / packaging directory) A
* cmake/ (CMake-related files ) -
* old/ (new directory for deprecated files) A
* packaging/ (Nullsoft Scriptable Install System for Windows files) -
* perf/ (Performance tests) -
* snap/ (Canonical's Snapcraft app store files) -
* synfig-core/ (Synfig CLI and lib source) +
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

## References
* [.github directory overview](https://stackoverflow.com/questions/60507097/is-there-an-overview-of-what-can-go-into-a-github-dot-github-directory/61301254#61301254)
* [Transifex's "Using the client" docs](https://developers.transifex.com/docs/using-the-client)