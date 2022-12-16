* png export on cmake breaks when target is png or magick++, not imagemagick
* the autotools debug file does some undocumented magic of copying the build.conf file (if the user created one) to the build dir
* using namespace std is the cause of breakable when building with the autotools... therefore a coding style guide is needed
* If there's a debug build mode it probably should have verbose... V=1 or VERBOSE=1