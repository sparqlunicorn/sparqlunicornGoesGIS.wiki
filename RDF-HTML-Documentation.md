The SPARQLing Unicorn Plugin starting from version 0.14 allows the creation of static HTML documentation for given RDF files.

The documentation is meant to represent data saved in an RDF file and is not to be confused with a tool like [Widoco](https://github.com/dgarijo/Widoco) or [pylode](https://github.com/RDFLib/pyLODE) which target the documentation of classes and properties of the ontology model only.

A better equivalent is an ontology browser such as the abandoned [pubby](https://github.com/cygri/pubby) project or one of its successors [GeoPubby](https://github.com/i3mainz/geopubby), which resolved URIs hosted in a SPARQL endpoint to HTML pages.

### Rendering Process
For a given namespace to be rendered in HTML, the SPARQLing Unicorn plugin analyzes the RDF file, creates a list of owl:NamedIndividual to be rendered and creates one HTML page per owl:NamedIndividual relative to the given namespace URI.
The plugin checks the individuals for specific properties and literal values, which prompt a slightly different HTML rendering result:
* Geoliterals supported by the SPARQLing Unicorn QGIS plugin: Results in an HTML page with a leaflet map view
* Image Formats (PNG, JPG, GIF, BMP): Results in an HTML page with images listed on top, if necessary in a slideshow
* Label properties and comment properties supported by the SPARQLing Unicorn QGIS plugin: Become titles of the HTML page

