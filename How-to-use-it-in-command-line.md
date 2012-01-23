CassandraUnit provide a command line tools to load Data Set in your cassandra cluster.

## Installation

1. Get the latest CassandraUnit distribution (cassandra-unit-<version>-bin.tar.gz) :

 * from the github download section [here](https://github.com/jsevellec/cassandra-unit/downloads)
 * from the central maven repository [here](http://search.maven.org/#browse%7C1133767736)

2. extract the distribution into the directory of your choice

3. add the bin directory of the distribution to your path (to allow the use of the command everywhere) 

4. execute : "cu-loader" (it's the name of the command)

If the usage is printed, everything is ok :
    

    Missing required options: f, h, p
    usage: CassandraUnitLoader is a tool to load CassandraUnit data Set into cassandra cluster
     -f,--file                      dataset to load
     -h,--host <arg>                target host (required)
     -o,--onlySchema                only load schema (optional)
     -p,--port <arg>                target port (required)
     -r,--replicationFactor <arg>   override the replication factor set in the dataset (optional)
     -s,--strategy <arg>            override the strategy set in the dataset (optional)
