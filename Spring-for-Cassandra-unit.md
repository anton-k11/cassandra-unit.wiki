## Overview

The [Spring TestContext Framework](http://docs.spring.io/spring/docs/current/spring-framework-reference/html/integration-testing.html#testcontext-framework) provides annotation-driven unit and integration testing support.

*cassandra-unit-spring* provides a way to use Cassandra Unit with the Spring TestContext Framework.


## Annotations

The magic is in [CassandraUnitTestExecutionListener](https://github.com/jsevellec/cassandra-unit/blob/master/cassandra-unit-spring/src/main/java/org/cassandraunit/spring/CassandraUnitTestExecutionListener.java) class which implements [TestExecutionListener](http://static.springsource.org/spring/docs/3.2.x/javadoc-api/org/springframework/test/context/TestExecutionListener.html). This listener finds the CassandraUnit annotations:
* [@EmbeddedCassandra](https://github.com/jsevellec/cassandra-unit/blob/master/cassandra-unit-spring/src/main/java/org/cassandraunit/spring/EmbeddedCassandra.java): annotation to start an embedded Cassandra which *is mandatory*.
* [@CassandraDataSet](https://github.com/jsevellec/cassandra-unit/blob/master/cassandra-unit-spring/src/main/java/org/cassandraunit/spring/CassandraDataSet.java): annotation to load CQL, JSON, YAML or XML dataset. It is *not mandatory*.

If you use these annotations by default, you can replace them with [@CassandraUnit](https://github.com/jsevellec/cassandra-unit/blob/master/cassandra-unit-spring/src/main/java/org/cassandraunit/spring/CassandraUnit.java) which is _meta-annotated_ with `@EmbeddedCassandra` and `@CassandraDataSet`.

## Configuration

In your pom.xml, you have to add the *cassandra-unit-spring* maven dependency.

```xml
  <dependency>
    <groupId>org.cassandraunit</groupId>
    <artifactId>cassandra-unit-spring</artifactId>
    <version>2.0.2.0</version>
  </dependency>
```
Older versions: 1.2.0.1
## Use cases

It's time to use *cassandra-unit-spring*.

The following snippet uses basic Spring configuration and [@CassandraUnit](https://github.com/jsevellec/cassandra-unit/blob/master/cassandra-unit-spring/src/main/java/org/cassandraunit/spring/CassandraUnit.java) which is the simplest configuration.

```java
@RunWith(SpringJUnit4ClassRunner.class)
@ContextConfiguration
@TestExecutionListeners(
  listeners = CassandraUnitTestExecutionListener.class,
  mergeMode = MERGE_WITH_DEFAULTS
)
@CassandraUnit
public class MyCassandraUnitTest {

  @Test
  public void xxx_xxx() {
  }

}

```

[CassandraUnitTestExecutionListener](https://github.com/jsevellec/cassandra-unit/blob/master/cassandra-unit-spring/src/main/java/org/cassandraunit/spring/CassandraUnitTestExecutionListener.java) finds the [@CassandraUnit](https://github.com/jsevellec/cassandra-unit/blob/master/cassandra-unit-spring/src/main/java/org/cassandraunit/spring/CassandraUnit.java) annotation and tries to start an Embedded Cassandra with default configuration and load default data set. We explain the default configuration and data set in the next snippet.

This snippet directly uses `@CassandraDataSet` and `@EmbeddedCassandra`.

```java
@RunWith(SpringJUnit4ClassRunner.class)
@ContextConfiguration
@TestExecutionListeners(
  listeners = CassandraUnitTestExecutionListener.class,
  mergeMode = MERGE_WITH_DEFAULTS
)
@CassandraDataSet
@EmbeddedCassandra
public class MyCassandraUnitTest {
  
  @Test
  public void xxx_xxx() {
  }

}
```
`CassandraUnitTestExecutionListener` finds the `@CassandraDataSet` and `@EmbeddedCassandra` annotations and tries to start an Embedded Cassandra with default configuration and load the default data set.

[@EmbeddedCassandra](https://github.com/jsevellec/cassandra-unit/blob/master/cassandra-unit-spring/src/main/java/org/cassandraunit/spring/EmbeddedCassandra.java) default configuration is:
- `configuration`: a Cassandra configuration file which is [cu-cassandra.yaml](https://github.com/jsevellec/cassandra-unit/blob/master/cassandra-unit/src/main/resources/cu-cassandra.yaml) by default and provided by cassandra-unit
- `clusterName`: name of Cassandra cluster, "Test Cluster" by default
- `host`: host of Cassandra cluster; "127.0.0.1" by default
- `port`: port of Cassandra cluster; 9142 by default (CQL), use 9171 for Thrift (JSON, YAML or XML)

[@CassandraDataSet](https://github.com/jsevellec/cassandra-unit/blob/master/cassandra-unit-spring/src/main/java/org/cassandraunit/spring/CassandraDataSet.java) default configuration is:
- `value`: a set of classpath file path; all files *must be* the same type
- `keyspace`: keyspace in which you want to load dataset; by default is "cassandra_unit_keyspace" and only needed CQL case
- `type`: type of dataset, cql by default. xml, json, and yaml are also available


The following snippet show you how to customize Cassandra Unit Spring Annotations.
```java
@RunWith(SpringJUnit4ClassRunner.class)
@ContextConfiguration("/default-context.xml")
@TestExecutionListeners(
  listeners = CassandraUnitTestExecutionListener.class,
  mergeMode = MERGE_WITH_DEFAULTS
)
@CassandraDataSet(value = "cql/dataset1.cql", keyspace = "mykeyspace")
@EmbeddedCassandra(configuration = "cassandra.yaml", clusterName = "Test Cluster", host = "127.0.0.1", port = 9142)
public class MyCassandraUnitTest {
  
  @Test
  public void xxx_xxx() {
  }

}
```

The following snippet shows you how to use annotations with YAML files.

```java
@RunWith(SpringJUnit4ClassRunner.class)
@ContextConfiguration("classpath:/default-context.xml")
@TestExecutionListeners(
  listeners = CassandraUnitTestExecutionListener.class,
  mergeMode = MERGE_WITH_DEFAULTS
)
@CassandraDataSet(value = { "yaml/dataset1.yaml",  "yaml/dataset2.yaml" }, keyspace = "mykeyspace", type = DataSetFileExtensionEnum.yaml)
@EmbeddedCassandra(configuration = "cassandra.yaml", clusterName = "Test Cluster", host = "127.0.0.1", port = 9142)
public class MyCassandraUnitTest {
  
  @Test
  public void xxx_xxx() {
  }

}
```

Have fun with *cassandra-unit-spring* :)
