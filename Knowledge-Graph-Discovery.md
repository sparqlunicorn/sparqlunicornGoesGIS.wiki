The SPARQLing Unicorn plugin allows the discovery and exploration of a given knowledge graph resource. This page introduces the ways to do this.

We use the AtlantGIS triple store data (https://github.com/kacebe/AtlantGIS/blob/master/screenshots/atlantgis_sites01.png) as an example in this entry.

## Discovery using the Geoconcepts Tab

The Geoconcepts tab shows the result of classes that are known to have at least one instance with a geometry representation attached.
![image](https://user-images.githubusercontent.com/5874375/196824829-339ddaea-ed6e-4686-9405-566f0efffefb.png)

One double-clicking any entry in the GeoConcepts tab, a layer of all instances that are associated with geometry will be loaded into QGIS.
If a coordinate reference system is defined in the knowledge graph, it will be set as the coordinate reference system of the layer.

![image](https://user-images.githubusercontent.com/5874375/196825070-12ba3378-b389-4df2-8692-3e4aa0d939a1.png)

The context menu of every entry in the GeoConcepts Tab allows for collecting more information about the instances before querying the layer to QGIS.
In particular, it allows the viewing of common attributes associated with a concept. These attributes do not have to be present at EVERY instance and may be present multiple times at one instance.
![image](https://user-images.githubusercontent.com/5874375/196825533-e8157f5c-831f-4460-a55d-22fee4ba507e.png)

The above image shows the "data schema view" of one GeoConcept. DatatypeProperties which are connected to an immediate value, are shown in green. Blue Properties show relations to other instances in the knowledge graph. More specialized properties, e.g., for Geometries, labels, or descriptions, are also highlighted.
For each property, a short preview of the values allows an assessment of the data before querying it in the same window.
![image](https://user-images.githubusercontent.com/5874375/196825962-3ef7a4ed-2dcc-4a32-b8d9-423980d48aeb.png)

The related concepts dialog allows viewing the connections of the selected GeoConcept to other concepts in the knowledge graph.
In the above example, we learn that the selected class "Site" is referenced by a class "Find" and has a connection to the class "Point". In the context of Atlantgis the class "Find" symbolizes a Findspot which may be comprised of many sites described by a point geometry.



## Discovery using the Classtree

### Context Menu Options

## Discovering related concepts

## Discovery using the Search Dialog