[OrientDB](http://www.orientdb.com) is used as the main database in the project. 

For an introduction to graph databases and the notions of Vertices and Edges look [here](http://www.slideshare.net/knowfrominfo/titan-big-graph-data-with-cassandra)

This is the main database where we keep all user/activity data, it can query using lucene and spatial. we use other databases only for caching etc.
Sub-entities of POJOS are saved as JSON strings (when we don't want to look them up) so we are compatible with all databases instead of saving a serializable object.

One common scenario is to bind relations with edges but for faster access also cache the relationship in a Vertex property.

There is no use of ORM just a custom ORM-like class that uses Apache Beanutils to map JSON to POJO and also to fetch data from objects connected through relationships. 