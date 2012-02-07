It is possible to store different column value with different type into the same colum family. You can do this by using function inside your dataSet :

- don't set defaultValueType in the columnFamily
- associate for each column value element a function to set the type of the data like that :

    `<value>long(1)</value>`    

It allows to store different data value with different type into the same colum family. If you don't specify a function into a column value, the default type BytesType will be used to store the value.

Here is the list of available functions :

* "bytes()"
* "integer()"
* "lexicaluuid()"
* "long()"
* "utf8()"
* "timeuuid()"
* uuid()"