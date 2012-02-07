_Since the version 0.8.0.2_

A description of all atributes you can set is available here :
[What can you set into a dataSet?] (What-can-you-set-into-a-dataSet)

Here is a skeleton of a JSon DataSet :

	{
	    "name" : "",
	    "replicationFactor" : "",
	    "strategy" : "",
	    "columnFamilies" : [{
	        "name" : "",
	        "type" : "",
	        "keyType" : "",
	        "comparatorType" : "",
	        "subComparatorType" : "",
	        "defaultColumnValueType" : "",
	        "columnsMetadata" : [{
	            "name" : "",
	            "validationClass : "",
	            "indexType"
	        },
	        ...
	        ]
	        "rows" : [{
	            "key" : "",
	            "columns" : [{
	                "name" : "",
	                "value" : ""
	            },
	            ...
	            ],
	            ...
	            // OR
	            ...
	            "superColumns" : [{
	                "name" : "",
	                "columns" : [{
	                    "name" : "",
	                    "value" : ""
	                },
	                ...
	                ]
	            },
	            ...
	            ]
	        },
	        ...
	        ]
	    },
	    ...
	    ]
	}

In this skeleton you can see all the thing you can specify in a Json DataSet.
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
* defaultColumnValueType (optional) : The Data Type of the Column value to choose between :
    * "BytesType" (as default)
    * "IntegerType"
    * "LexicalUUIDType"
    * "LongType"
    * "TimeUUIDType"
    * "UTF8Type"
    * "UUIDType"
    * "CounterColumnType" (to define the column family as a counter column family) _Since the version 0.8.0.4_

(If you want to set different type into column value, use "Function for value" which is explained below.)

* columnMetadata : a list of column metadata _Since the version 1.0.1.2_
* row (optional) : a list of row

### colummMetadata level (_Since the version 1.0.1.2_)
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

    "value" : "long(1)"

It allows to store different data value with different type into the same colum family. If you don't specify a function into a column value, the default type BytesType will be used to store the value.

Here is the list of available functions :

* "bytes()"
* "integer()"
* "lexicaluuid()"
* "long()"
* "utf8()"
* "timeuuid()"
* uuid()"
