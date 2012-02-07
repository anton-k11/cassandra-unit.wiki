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
Here is a description of theses elements  :
[What can you set into a dataSet?] (What-can-you-set-into-a-dataSet)
