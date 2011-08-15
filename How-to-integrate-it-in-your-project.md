There is many ways to integrate CassandraUnit in your project

* If you are using Maven, CassandraUnit is available in Maven central repository.
So you can just edit your pom.xml and add this test dependency:

		<dependency>
			<groupId>org.cassandraunit</groupId>
			<artifactId>cassandra-unit</artifactId>
			<version>0.8.0.2.1</version>
			<scope>test</scope>
		</dependency>

* You can get jar at this url :
[Maven repository download](http://search.maven.org/#search%7Cga%7C1%7Ccassandra-unit)

* You can build it :
To build it you need to have an installation of maven version >=2.x
You have to :
    * Clone the git repository from a tag to get a special version or from master if your want to get on top of it.
    * execute at the source home directory (where there is the pom.xml) : mvn package



