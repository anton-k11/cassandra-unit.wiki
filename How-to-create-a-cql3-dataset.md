_Since the version 1.2.0.1_

Cassandra-unit support CQL3 script as input dataset to load data.

Here is a full description of the CQL3 language : http://www.datastax.com/docs/1.1/references/cql/index

Internally, to be able to run CQL Script against cassandra-instance (embedded or not), we are using the new cassandra-java-driver.

cassandra-unit CQL dataset support :
* Multi statements per dataSet 
* Multi lines statements

Each statement has to be closed with ";"

By default, cassandra-unit in managing for you the keyspace creation/deletion. So, for example, your CQL Script don't need to provide the keyspace creation statement as the first statement.

To not delegate the creation/deletion of the keyspace, just set the appropriate value when instanciating your CQLdataset

