There is different possibilities to use CassandraUnit.
There is two main features :

* The first is to start an embedded Cassandra Server in your JVM.
* The second is to load Data into a Cassandra Server (embed or not).

You cans use both features separately or together.


## Native Approach
One simple way is to use native Api : 

To start an Embedded cassandra Server you have to : 
    
    EmbeddedCassandraServerHelper.startEmbeddedCassandra();

If this method has been already called, nothing will happen, Cassandra still be started.
The embedded Cassandra server, for now, is started on 'localhost:9171'.

To load

## using AbstractCassandraUnit4TestCase
CassandraUnit provide an Abstract JUnit Test Case to extend to simplify the use of Cassandra for extends test classes.


