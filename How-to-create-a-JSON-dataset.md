_Since the version 0.8.0.2_

A description of all elements you can set is available here :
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
	        "comment" : "amazing comment",
	        "compactionStrategy" : "LeveledCompactionStrategy",
	        "compactionStrategyOptions" : [{
	            "name" : "sstable_size_in_mb",
	            "value": "10"
	        }],
	        "gcGraceSeconds" : "9999",
	        "maxCompactionThreshold" : "31",
	        "minCompactionThreshold" : "3",
	        "readRepairChance" : "0.1",
	        "replicationOnWrite" : "false",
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

Here is a simple example : 


	{
	    "name" : "beautifulKeyspaceName",
	    "columnFamilies" : [{
	        "name" : "beautifulColumnFamilyName",
	        "rows" : [{
	            "key" : "10",
	            "columns" : [{
	                "name" : "11",
	                "value" : "11"
	            },
	            {
	                "name" : "12",
	                "value" : "12"
	            }]
	        },
	        {
	            "key" : "20",
	            "columns" : [{
	                "name" : "21",
	                "value" : "21"
	            }]
	        }]
	    },
	    {
	        "name" : "otherColumnFamilyName",
	        "type" : "SUPER",
	        "rows" : [{
	            "key" : "10",
	            "superColumns" : [{
	                "name" : "1100",
	                "columns" : [{
	                    "name" : "1110",
	                    "value" : "1110"
	                },
	                {
	                    "name" : "1120",
	                    "value" : "1120"
	                }]
	            },
	            {
	                "name" : "1200",
	                "columns" : [{
	                    "name" : "1210",
	                    "value" : "1210"
	                },
	                {
	                    "name" : "1220",
	                    "value" : "1220"
	                }]
	            }]
	        }]
	    }]
	}

Here is a more complex example  :


	{
	    "name" : "otherKeyspaceName",
	    "replicationFactor" : 1,
	    "strategy" : "org.apache.cassandra.locator.SimpleStrategy",
	    "columnFamilies" : [{
	        "name" : "beautifulColumnFamilyName",
	        "type" : "STANDARD",
	        "keyType" : "UTF8Type",
	        "comparatorType" : "LongType",
	        "defaultColumnValueType" : "UTF8Type",
	        "rows" : [{
	            "key" : "key10",
	            "columns" : [{
	                "name" : "11",
	                "value" : "value11"
	            },
	            {
	                "name" : "12",
	                "value" : "value12"
	            }]
	        },
	        {
	            "key" : "key20",
	            "columns" : [{
	                "name" : "21",
	                "value" : "value11"
	            },
	            {
	                "name" : "12",
	                "value" : "uuid(13816710-1dd2-11b2-879a-782bcb80ff6a)"
	            }]
	        }]
	    },
	    {
	        "name" : "otherBeautifulColumnFamilyName",
	        "type" : "SUPER",
	        "keyType" : "TimeUUIDType",
	        "comparatorType" : "UTF8Type",
	        "subComparatorType" : "LongType",
	        "defaultColumnValueType" : "UTF8Type",
	        "rows" : [{
	            "key" : "13816710-1dd2-11b2-879a-782bcb80ff6a",
	            "superColumns" : [{
	                "name" : "name11",
	                "columns" : [{
	                    "name" : "111",
	                    "value" : "value111"
	                },
	                {
	                    "name" : "112",
	                    "value" : "value112"
	                }]
	            },
	            {
	                "name" : "name12",
	                "columns" : [{
	                    "name" : "121",
	                    "value" : "value121"
	                },
	                {
	                    "name" : "122",
	                    "value" : "value122"
	                }]
	            }]
	        },
	        {
	            "key" : "13818e20-1dd2-11b2-879a-782bcb80ff6a",
	            "superColumns" : [{
	                "name" : "name21",
	                "columns" : [{
	                    "name" : "211",
	                    "value" : "value211"
	                },
	                {
	                    "name" : "212",
	                    "value" : "value212"
	                }]
	            },
	            {
	                "name" : "name22",
	                "columns" : [{
	                    "name" : "221",
	                    "value" : "value122"
	                },
	                {
	                    "name" : "122",
	                    "value" : "integer(231)"
	                }]
	            }]
	        }]
	    },
	    {
	        "name" : "columnFamilyWithSecondaryIndex",
	        "type" : "STANDARD",
	        "keyType" : "UTF8Type",
	        "comparatorType" : "UTF8Type",
	        "defaultColumnValueType" : "UTF8Type",
	        "columnsMetadata" : [{
	        	"name" : "firstName",
	        	"validationClass" : "UTF8Type",
	        	"indexType" : "KEYS"
	        },
	        {
	        	"name" : "age",
	        	"validationClass" : "LongType",
	        	"indexType" : "KEYS"
	        }],
	        "rows" : [{
	            "key" : "key10",
	            "columns" : [{
	                "name" : "firstName",
	                "value" : "Chuck"
	            },
	            {
	                "name" : "age",
	                "value" : "long(70)"
	            }]
	        },
	        {
	            "key" : "key11",
	            "columns" : [{
	                "name" : "firstName",
	                "value" : "me"
	            },
	            {
	                "name" : "age",
	                "value" : "long(30)"
	            }]
	        }]
	    }]
	}