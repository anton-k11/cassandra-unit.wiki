A dataSet is, as his name says, a Set of data containing 2 type of information :

* A keyspace structure (to define column family)
* A keyspace data (to load data into columnFamily)

For now there is a three DataSet format allowed to load data with the DataLoader of CassandraUnit :

* Xml : [How to create a Xml DataSet?](wiki/How-to-create-a-xml-dataset)
* Json : [How to create a Json DataSet?](wiki/How-to-create-a-json-dataset)
* Yaml : [How to create a Yaml DataSet?](wiki/How-to-create-a-yaml-dataset)


You can create you own implementation of DataSet (by implementing the DataSet Interface).

