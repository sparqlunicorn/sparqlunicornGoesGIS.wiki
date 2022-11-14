The SPARQLing Unicorn Plugin starting from version 0.15 allows the creation of static HTML documentation for given RDF files.

The documentation is meant to represent data saved in an RDF file and is not to be confused with a tool like [Widoco](https://github.com/dgarijo/Widoco) or [pylode](https://github.com/RDFLib/pyLODE) which target the documentation of classes and properties of the ontology model only.

A better equivalent is an ontology browser such as the abandoned [pubby](https://github.com/cygri/pubby) project or one of its successors [GeoPubby](https://github.com/i3mainz/geopubby), which resolved URIs hosted in a SPARQL endpoint to HTML pages.

### Rendering Process
For a given namespace to be rendered in HTML, the SPARQLing Unicorn plugin analyzes the RDF file, creates a list of [owl:NamedIndividual](http://www.w3.org/2002/07/owl#NamedIndividual) to be rendered and creates one HTML page per [owl:NamedIndividual](http://www.w3.org/2002/07/owl#NamedIndividual) relative to the given namespace URI.
The plugin checks the individuals for specific properties and literal values, which prompt a slightly different HTML rendering result:
* Geoliterals supported by the SPARQLing Unicorn QGIS plugin: Results in an HTML page with a leaflet map view
* Image Formats (PNG, JPG, GIF, BMP): Results in an HTML page with images listed on top, if necessary in a slideshow
* Label properties and comment properties supported by the SPARQLing Unicorn QGIS plugin: Become titles of the HTML page

#### Data exports

The data export is not limited to HTML pages only. For each so-rendered [owl:NamedIndividual](http://www.w3.org/2002/07/owl#NamedIndividual), the following files are created:
* The HTML file
* An equivalent TTL file
* A JSON file which is used by the homepage's JavaScript for preview data

In addition, if not hindered by webspace constraints, a TTL file per directory, including the data of all underlying directories, is created.

### Application Example
Suppose we would like to create an HTML documentation of an RDF dataset that includes a set of point coordinates of parts of the ancient Roman border Limes from the following sources: https://github.com/Research-Squirrel-Engineers/limes/tree/main/ttl

![image](https://user-images.githubusercontent.com/5874375/197415461-565ce47a-28a2-4aa0-9b99-67fe48d8deb4.png)

At first, one RDF file, the Limes Noricum File, is loaded in the SPARQLing Unicorn QGIS Plugin.
The plugin proposes a list of namespaces that are used throughout the file. Commonly, one of these namespaces will be used to encode the data instances that we are interested in rendering in HTML.
In this case, the correct namespace to choose is http://lod.squirrel.link/data/limes 
If this namespace is not general enough, it can be edited, e.g., shortened.

![image](https://user-images.githubusercontent.com/5874375/197415596-bb66f517-4503-4e4c-9810-ed757e102368.png)

Next, we choose an export path where the HTML is generated and press "Create Documentation".
The documentation for the chosen RDF dataset will be created in HTML.
In the limes use case, we have more RDF files of the same type, that is, RDF files exposing more data under the same namespace http://lod.squirrel.link/data/limes .

They can be rendered in HTML in the same way, but if the same output path is chosen, the results of the HTML exports will be merged, and single navigation out of all results will be generated.

The result of the Limes example can be viewed here: https://research-squirrel-engineers.github.io/limes/

![image](https://user-images.githubusercontent.com/5874375/201691586-7d4a3556-0580-41ae-8362-da1e6e0c116c.png)

Each link on this page will point to the result of the individual RDF conversion. 
However, all HTML pages are integrated so that one can navigate between all Limes datasets in HTML.

All resources in HTML are self-contained, that is, they will work out of the box, even on a local PC, without web hosting. Some non-essential functionality needs the HTML data to be hosted on a webspace, for example, a GitHub page of a GitHub repository.
