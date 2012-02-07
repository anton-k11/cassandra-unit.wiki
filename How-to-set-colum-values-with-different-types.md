It is possible to store different column value with different type into the same colum family. You can do this by using function inside your dataSet :

* don't set defaultValueType in the columnFamily level
* associate for each column value element a function to set the type of the data like that (depending on your dataSet format :

    * Xml  : `<value>long(1)</value>`    
    * JSON : `"value" : "long(1)"`
    * Yaml : `{name: columnName1, value: long(1)}` 


It allows to store different data values with different type into the same colum family. If you don't specify a function into a column value, the default type "BytesType" will be used to store the value.

Here is the list of available functions :

* "bytes()"
* "integer()"
* "lexicaluuid()"
* "long()"
* "utf8()"
* "timeuuid()"
* uuid()"