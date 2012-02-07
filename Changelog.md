##1.0.3.1
- adding CompositeType capacity on key and column name! [more...](How-to-use-composite-type)
- adding EmbeddedCassandraServerHelper.startEmbeddedCassandra(String yamlFile) (issue #8) [more...](How-to-use-it-in-your-code)
- update dependency of hector to the 1.0-3
- update dependency of cassandra-all to 1.0.6

##1.0.1.4
- command line to load data (cu-loader) [more...](How-to-use-it-in-command-line)
- set the default validator on column family when creating schema (issue #7)
- set the name of column metadata into indexName if indexType is not set (issue #6)

##1.0.1.3
- Hex String are decoded when BytesType is set (or by default) (issue #5)

##1.0.1.2
- support of secondary index (issue #3) [more...](How-to-create-a-xml-dataset)
- support @rule to create test without enforcing a class extension issue (issue #4) [more...](How-to-use-it-in-your-code)

##1.0.1.1
- upgrade dependencies of hector to 1.0-1 and cassandra to 1.0.0

##0.8.0.3.1
- upgrade dependencies of hector to 0.8.0-3 and cassandra to 0.8.7

##0.8.0.2.4
- Counter Column Family (standard and super) (issue #1)

##0.8.0.2.3
- Yaml dataSet [more...](How-to-create-a-yaml-dataset)

##0.8.0.2.2
- Json dataSet [more...](How-to-create-a-json-dataset)

##0.8.0.2.1
- Xml dataSet [more...](How-to-create-a-xml-dataset)
- BytesType
- IntegerType
- LexicalUUIDType
- LongType
- TimeUUIDType
- UTF8Type
- UUIDType
- function defining type for (column) value