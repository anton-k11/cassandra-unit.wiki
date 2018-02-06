Composite Type is a cool feature of Hector and Cassandra. 

It allow to define a key or a column name with a concatenation of data of different type.

With CassanraUnit,  you can use CompositeType in 2 places :
* row key
* column name

### 1. Declare the composite type

you have to set the composite Type in the "keyType" (for row key) or comparatorType (for columnname) element of your columnFamily :

`CompositeType(<type1>,<type2>,...<typeN>)`

example : `CompositeType(UTF8Type,UTF8Type,LongType)`

Available type are :

  * "BytesType"
  * "IntegerType"
  * "LexicalUUIDType"
  * "LongType"
  * "TimeUUIDType"
  * "UTF8Type"
  * "UUIDType"

### 2. set your  data 

You have to set your data in to "key" (for row key) or "name" (for column name) like that :

`data1:data2:...:dataN`

example : `france:jsevellec:31`


Here is a xml dataSet  example (an extract) : 

		<columnFamily>
			<name>columnFamilyWithCompositeType</name>
			<type>STANDARD</type>
			<keyType>CompositeType(LongType,UTF8Type)</keyType>
			<comparatorType>CompositeType(UTF8Type,IntegerType,UTF8Type)</comparatorType>
			<defaultColumnValueType>UTF8Type</defaultColumnValueType>
			<row>
				<key>10:azerty</key>
				<column>
					<name>aa:10:aa</name>
					<value>Chuck</value>
				</column>
				<column>
					<name>aa:10:ab</name>
					<value>Larry</value>
				</column>
			</row>
		</columnFamily>

Here is a JSON dataSet example (extract) : 

    {
        "name" : "columnFamilyWithCompositeType",
        "type" : "STANDARD",
        "keyType" : "CompositeType(LongType,UTF8Type)",
        "comparatorType" : "CompositeType(UTF8Type,IntegerType,UTF8Type)",
        "defaultColumnValueType" : "UTF8Type",
        "rows" : [{
            "key" : "10:azerty",
            "columns" : [{
                "name" : "aa:10:aa",
                "value" : "Chuck"
            },
            {
                "name" : "aa:10:ab",
                "value" : "Larry"
            }]
        }]
    }

Here is a Yaml DataSet example (extract) : 

    - name: columnFamilyWithCompositeType
      type: STANDARD
      keyType: CompositeType(LongType,UTF8Type)
      comparatorType: CompositeType(UTF8Type,IntegerType,UTF8Type)
      defaultColumnValueType: UTF8Type 
      rows:
      - key: "10:azerty"
        columns:
        - {name: "aa:10:aa", value: Chuck}
        - {name: "aa:10:ab", value: Larry}
