For each RDF resource, the SPARQLing Unicorn QGIS plugin tries to load a representation of RDF classes and instances which are to be visualized in various forms.

## Class Tree Legend

* <img src="https://raw.githubusercontent.com/sparqlunicorn/sparqlunicornGoesGIS/master/resources/icons/class.png" width=15/> **Class**: An RDF class, OWL class, or an equivalent concept
* <img src="https://raw.githubusercontent.com/sparqlunicorn/sparqlunicornGoesGIS/master/resources/icons/geoclass.png" width=15/> **GeoClass**: A Class with at least one instance associated with a known geotriplepattern
* <img src="https://raw.githubusercontent.com/sparqlunicorn/sparqlunicornGoesGIS/master/resources/icons/halfgeoclass.png" width=15/> **HalfGeoClass**: A Class for which instances with and without geotriplepattern are detected by the plugin
* <img src="https://raw.githubusercontent.com/sparqlunicorn/sparqlunicornGoesGIS/master/resources/icons/linkedgeoclass.png" width=15/> **Linked Geo Class**: A Class with at least one instance that is linked to another instance associated with a known geotriplepattern
* <img src="https://raw.githubusercontent.com/sparqlunicorn/sparqlunicornGoesGIS/master/resources/icons/instance.png" width=15/> **Instance**: An RDF resource associated with a type property (e.g. rdf:type) to a Class
* <img src="https://raw.githubusercontent.com/sparqlunicorn/sparqlunicornGoesGIS/master/resources/icons/geoinstance.png" width=15/> **GeoInstance**: An instance associated with a known geotriplepattern
* <img src="https://raw.githubusercontent.com/sparqlunicorn/sparqlunicornGoesGIS/master/resources/icons/linkedgeoinstance.png" width=15/> **Linked Geo Instance**: An instance which is linked to another instance associated with a known geotriplepattern
* <img src="https://raw.githubusercontent.com/sparqlunicorn/sparqlunicornGoesGIS/master/resources/icons/featurecollection.png" width=15/> **FeatureCollection**: A feature collection defined purely in RDF, for example as a geo:FeatureCollection or as a skos:Collection with a member property (e.g. rdfs:member) to link to instances of GeoClasses
* <img src="https://raw.githubusercontent.com/sparqlunicorn/sparqlunicornGoesGIS/master/resources/icons/geometrycollection.png" width=15/> **GeometryCollection**: A collection of geometry instances defined purely in RDF, for example as a geo:GeometryCollection or as a skos:Collection with a member property (e.g. rdfs:member) to link to instances of Geometries
