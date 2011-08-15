A dataSet is, as his name says, a Set of data containing 2 type of information :
* A keyspace structure (to define column family)
* A keyspace data (to load data into columnFamily)

For now there is a one DataSet format allowed to load data with the DataLoader of CassandraUnit : this is XML.
(other format will be available in the future like json or yaml).

You can implement your own DataSet, if you want. It's just an Interface to 2 method to implement.

## XML DataSet
Here you can find the Xml Schema Definition for the Xml DataSet : [dataSet.xsd](https://raw.github.com/jsevellec/cassandra-unit/cassandra-unit-0.8.0.2.1/src/main/xsd/dataset.xsd)
This XSD can help you to create a valid Xml DataSet. CassandraUnit validate your DataSet with this XSD before getting data into it.

Here is a skeleton of a DataSet :

	<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
	<keyspace xmlns="http://xml.dataset.cassandraunit.org">
		<name></name>
		<strategy></strategy>
		<replicationFactor></replicationFactor>
		<columnFamilies>
			<columnFamily>
				<name></name>
				<type></type>
				<keyType></keyType>
				<comparatorType></comparatorType>
				<defaultColumnValueType></defaultColumnValueType>
				<row>
					<key></key>
					<column>
						<name></name>
						<value></value>
					</column>
					...
					// or
					...
					<superColumn>
						<name></name>
						<column>
							<name></name>
							<value></value>
						</column>
						...
					</superColumn>
					...
				</row>
				...
			</columnFamily>
			...
		</columnFamilies>
	</keyspace>

