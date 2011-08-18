A dataSet is, as his name says, a Set of data containing 2 type of information :

* A keyspace structure (to define column family)
* A keyspace data (to load data into columnFamily)

For now there is a one DataSet format allowed to load data with the DataLoader of CassandraUnit : this is XML.
(other format will be available in the future like json or yaml).

You can implement your own DataSet, if you want. It's just an Interface to 2 method to implement.

