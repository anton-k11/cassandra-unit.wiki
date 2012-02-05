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
				<columnMetada>
					<name></name>
					<validationClass></validationClass>
					<indexType></indexType>
				</columnMetada>
				...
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

In this skeleton you can see all the thing you can specify in a Xml DataSet.
A lot of elements are optionals and work with default value.
Here is a description of theses elements :
### keyspace level :

* name : the name of the keyspace to create
* strategy (optional) : the strategy of the keyspace to choose between 
    * "org.apache.cassandra.locator.LocalStrategy" (as default)
    * "org.apache.cassandra.locator.NetworkTopologyStrategy"
    * "org.apache.cassandra.locator.SimpleStrategy"
* replicationFactor (optional) : the replication factor of the data in the keyspace. "1" as default.
* columnFamily : a list of column family.

### columnFamily level :

* name : the name of the Column Family
* type (optional) : the type of the Column Family to choose between :
    * "STANDARD" (as default)
    * "SUPER"
* keyType (optional) : The Data Type of the key to choose between :
    * "BytesType" (as default)
    * "IntegerType"
    * "LexicalUUIDType"
    * "LongType"
    * "TimeUUIDType"
    * "UTF8Type"
    * "UUIDType"
* comparatorType (optional) : The Data Type of the Column name to choose between :
    * "BytesType" (as default)
    * "IntegerType"
    * "LexicalUUIDType"
    * "LongType"
    * "TimeUUIDType"
    * "UTF8Type"
    * "UUIDType"
* subComparatorType (optional) : Not taken into account if your Column Family type is "STANDARD". The Data Type of the Sub Column name to choose between :
    * "BytesType" (as default)
    * "IntegerType"
    * "LexicalUUIDType"
    * "LongType"
    * "TimeUUIDType"
    * "UTF8Type"
    * "UUIDType"
* defaultColumnValueType (optional) : The Data Type of all Column value to choose between :
    * "BytesType" (as default)
    * "IntegerType"
    * "LexicalUUIDType"
    * "LongType"
    * "TimeUUIDType"
    * "UTF8Type"
    * "UUIDType"
    * "CounterColumnType" (to define the column family as a counter column family) _Since the version 0.8.0.4_

(If you want to set different yype into column value, ou can use "Function for value" which is explained below.)

* columnMetadata (optional) : a list of column metadata _Since the version 1.0.1.2_
* row (optional) : a list of row

### colummMetadata level
* name : the name of the column
* validationClass : the validationClass of the column value to choose between :
    * "BytesType" (as default)
    * "IntegerType"
    * "LexicalUUIDType"
    * "LongType"
    * "TimeUUIDType"
    * "UTF8Type"
    * "UUIDType"
* indexType (optional) : define if the column is indexed. Possible value are :
    * "KEYS"

### row level
* key : the key value of the row
* column (optional) : a list of column
* superColumn (optional) : a list of superColumn. Not taken into account if your Column Family type is "STANDARD".

### superColumn level
* name : the name of the super column
* column (optional) : a list of column

### column level
* name : the name of the column
* value (optional): the value of the column

## Function for value
It is possible to store different column value with different type into the same colum family.
- don't set defaultValueType in the columnFamily
- associate for each column value element a function to set the type of the data like that :

    <value>long(1)</value>    

It allows to store different data value with different type into the same colum family. If you don't specify a function into a column value, the default type BytesType will be used to store the value.

Here is the list of available functions :

* "bytes()"
* "integer()"
* "lexicaluuid()"
* "long()"
* "utf8()"
* "timeuuid()"
* uuid()"
