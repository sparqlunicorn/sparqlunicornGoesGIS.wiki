### Conversion of SRS

This function allows the conversion of geometry literals in a knowledge graph from one spatial reference system (SRS) to another.

Consider the following example:

`
ex:myplace geo:hasGeometry ex:myplace_geom .
ex:myplace_geom geo:asWKT "POINT(50,8.271111)"^^geo:wktLiteral .
`

The geometry ex:myplace_geom is represented by a Point geometry in WKT in the WGS84 spatial reference system definition.
The SPARQLing Unicorn plugin can convert this representation in the knowledge graph to any other spatial reference system that QGIS supports.

`
ex:myplace geo:hasGeometry ex:myplace_geom .
ex:myplace_geom geo:asWKT "<http://www.opengis.net/def/crs/EPSG/0/31467> POINT(5540795.522,3448188.065)"^^geo:wktLiteral .
`

Instances in the graph might, for example, be converted to the Gauss Krüger Zone 3 coordinate reference system, as shown above.

### Conversion of Literal types