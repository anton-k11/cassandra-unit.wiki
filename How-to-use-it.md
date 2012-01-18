There is different possibilities to use CassandraUnit.
There is two main features :

* The first is to start an embedded Cassandra Server in your JVM.
* The second is to load Data into a Cassandra Server (embedded or not).

You can use both features separately or together.

This section explains how to use API. The dataSet creation is explained in this section : [How to create a DataSet?](wiki/How-to-create-a-dataset)

## Native Approach
One simple way is to use native Api : 

To start an Embedded cassandra Server you have to : 
    
    EmbeddedCassandraServerHelper.startEmbeddedCassandra();

If this method has been already called, nothing will happen, Cassandra still be started.
The embedded Cassandra server, for now, is started on 'localhost:9171'.

To load data into a started Cassandra server (embedded or not) :

    DataLoader dataLoader = new DataLoader("TestCluster", "localhost:9171");
    dataLoader.load(new ClassPathXmlDataSet("simpleDataSet.xml"));

## using AbstractCassandraUnit4TestCase
CassandraUnit provides an Abstract JUnit Test Case to extend to simplify the use of Cassandra for extends test classes.

You have to :

* create a test class AbstractCassandraUnit4TestCase
* implement method `getDataSet` which has to return an instance of a DataSet.

In your test case, by inheritance, you hava access to `getKeyspace()`. This method gives you a Hector Keyspace on your Cassandra server.

You can see an example here : 

    package org.cassandraunit;

    import static org.hamcrest.Matchers.is;
    import static org.hamcrest.Matchers.notNullValue;
    import static org.junit.Assert.assertThat;

    import org.cassandraunit.dataset.IDataSet;
    import org.cassandraunit.dataset.xml.ClassPathXmlDataSet;
    import org.junit.Test;

    public class AutomaticallyStartAndLoadExtendedDataSetTest extends AbstractCassandraUnit4TestCase {

	    @Override
	    public IDataSet getDataSet() {
	    	    return new ClassPathXmlDataSet("extendedDataSet.xml");
	    }

	    @Test
	    public void shouldHaveLoadAnExtendDataSet() throws Exception {
            //here, a Cassandra server is started and your data from extendedDataSet.xml has been loaded
            // you can query or do what you want
		    assertThat(getKeyspace(), notNullValue());
		    assertThat(getKeyspace().getKeyspaceName(), is("otherKeyspaceName"));
	    }

    }

## using Junit4 @Rule
It's possible to use CassandraUnit without enforcing the use of AbstractCassandraUnit4TestCase by using @Rule
You have to declare a CassandraUnit attribute in your test with the @Rule annotation

You can see an example here :

    package org.cassandraunit;

    import static org.hamcrest.Matchers.is;
    import static org.hamcrest.Matchers.notNullValue;
    import static org.junit.Assert.assertThat;

    import org.cassandraunit.CassandraUnit;
    import org.cassandraunit.dataset.xml.ClassPathXmlDataSet;
    import org.junit.Test;

    public class AutomaticallyStartAndLoadExtendedDataSetTest {
	    @Rule
	    CassandraUnit cassandraUnit = new CassandraUnit(new ClassPathXmlDataSet("extendedDataSet.xml"));

	    @Test
	    public void shouldHaveLoadAnExtendDataSet() throws Exception {
            //here, a Cassandra server is started and your data from extendedDataSet.xml has been loaded
            // you can query or do what you want
		    assertThat(cassandraUnit.keyspace, notNullValue());
		    assertThat(cassandraUnit.keyspace.getKeyspaceName(), is("otherKeyspaceName"));
	    }

    }

