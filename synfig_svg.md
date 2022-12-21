The first thing is using the viewbox in svg to the canvas size? but there's image size, X and Y resolution, X and Y physical width, image area and image span in Synfig

## Current SVG Module
1. All the juicy stuff is in synfig-core/src/modules/mod_svg/svg_parser.cpp
2. Point of entry is the open_svg func and keep calling funcs until parser_node is called

## SVG Module goals
* Full Inkscape support for recent versions
* Notification of both explicitly unsupported and unknown nodes
* Compatibility options for ambiguous processing

## SVG 2 format
* XML 1.0 documents always have a single root element. There can be other outside elements, such as 
* The root element is an svg element, though there can be further svg elements inside

### Initially supported elements
* svg

* rect
* circle
* ellipse
* line
* polyline
* polygon

* path
* text


### Supported standard elements
* svg
* 

### Supported non-standard namespaces
* Inkscape svg nodes have Inkscape:label attribute, which should optionally be available as the layer name

### Explicitly unsupported standards
* XML XInclude
* The HTML namespaces allows embedding some HTML elements https://www.w3.org/TR/SVG/embedded.html#HTMLElements
    * video
    * audio
    * iframe
    * canvas
* Javascript
* SMIL (Synchronized Multimedia Integration Language)

Check https://www.w3.org/TR/SVG/struct.html#SVGElement

## GUI
* Option: viewbox to canvas size (yes/no)
* Option: inkscape:label instead of ID's for Synfig's layer names (yes/no)
* Option: resolve external entities (yes/no/ask)
* If there are any unsupported attributes inside a supported namespace, it should be told that they are not supported
* If there are any unsupported namespaces found, this should be given as feedback and told that they are not supported

## Testing
* I downloaded malaysia_sodipodi.svg from FreeCiv, GPLv2

## Resources
* https://www.w3.org/TR/xml/
* https://developer.mozilla.org/en-US/docs/Web/SVG/Element and https://www.w3.org/TR/SVG2/eltindex.html
* https://www.w3.org/Graphics/SVG/IG/resources/svgprimer.html
* https://www.w3.org/TR/SVG/struct.html#NewDocument or https://svgwg.org/svg2-draft/single-page.html
* https://developer.mozilla.org/en-US/docs/Web/SVG
* https://libxmlplusplus.sourceforge.net/reference/html/annotated.html and https://fossies.org/dox/libxml++-5.0.1/index.html
* https://wiki.synfig.org/Sif2svg a transform to do the opposite
* https://wiki.synfig.org/Doc:Svg2synfig
* https://forums.synfig.org/t/importing-svg-inkscape-images-into-synfig/670
* https://forums.synfig.org/search?q=svg
* https://www.reddit.com/r/synfig/comments/bx2a1d/why_cant_i_import_my_svg_file_in_synfig/