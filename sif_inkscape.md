Since I've decided to go the other route and add SVG import support to Synfig, I may just disregard Inkscape's .sif export... but this may still be useful, since standarizing the .sif format will have benefits

## Inkscape's .sif output files
* share/extensions/synfig_fileformat.py
* share/extensions/synfig_output.inx
* share/extensions/synfig_output.py
* share/extensions/synfig_prepare.py
* share/extensions/tests/test_synfig_output.py

## Inkscape's extension management info
* https://inkscape.org/develop/extensions/
* https://inkscape.org/contribute/testing/#running-unit-tests
There doesn't seem to be a coding style for extensions

## Synfig's .sif reading files
* synfig-core/src/synfig/loadcanvas.cpp
* synfig-core/src/synfig/savecanvas.cpp
synfig-core/src/synfig/ and synfig-core/src/modules have the files for default parameters

## Synfig's .sif format info
* https://wiki.synfig.org/Sif_Format

## Synfig's building instructions
* https://synfig-docs-dev.readthedocs.io/en/latest/

## Inkscape .sif export process
1. Inkscape reads extensions first through .inx files
2. The relevant .inx file loads 'synfig_fileformat.py', 'synfig_prepare.py', and then runs 'synfig_output.py'

## .sif especification
