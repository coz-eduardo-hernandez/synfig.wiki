## Legend
* +: keep in the top level directory
* A: create
* <: move to dir

Current files in the top level directory:

* .github/ (GitHub-related files) +
* .tx/ (Transifex project files) +
* .vscode/ (Visual Studio Code files) < build
* ETL/ (Synfig's Extended Template Library source files) +
* autobuild/ (autotools build files) < build
* bugs/ (old bug management files) < old
* build/ (new build / dist / packaging directory) A
* cmake/ (CMake-related files ) < old
* old/ (new directory for files to review) A
* packaging/ (Nullsoft Scriptable Install System for Windows files) < old
* perf/ (Performance tests) < old
* snap/ (Canonical's Snapcraft app store files) < old
* synfig-core/ (Synfig CLI and lib source) +
* synfig-docs/ (Old Synfig's documentation) < old
* synfig-osx/ (Synfig's macOS launcher files) < old
* synfig-studio/ (Synfig GUI source) +
* devtools/ (new directory for miscellaneous Synfig development tools) A
* vcpkg-ports/ (vcpkg package manager for Visual Studio files) < old
* .gitignore (untracked file specification) +
* .travis.yml
* .valgrind
* 1-install-vcpkg.bat < old
* 1-setup-linux-native.sh < old
* 1-setup-nix.sh < old
* 1-setup-osx-brew.sh < old
* 1-setup-windows-msys2.sh < old
* 2-build-cmake.sh < old
* 2-build-debug.sh < old
* 2-build-msys-cmake.sh < old
* 2-build-production.sh < old
* 3-package-osx-dmg.sh < old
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

## Process
The idea is to do the changes above, then go through the 'old/' and review each file for usefulness. Outcomes can be things such as deletion, moving to another directory such as 'devtools/' or merging with other files, but there are no rules.

At the end, 'old/' is deleted and the top-level directory should be documented, however documenting nested directories is overkill and too much work.

## References
* [.github directory overview](https://stackoverflow.com/questions/60507097/is-there-an-overview-of-what-can-go-into-a-github-dot-github-directory/61301254#61301254)
* [Transifex's "Using the client" docs](https://developers.transifex.com/docs/using-the-client)