Here you can find the Xml Schema Definition for the Xml DataSet : [dataSet.xsd](https://raw.github.com/jsevellec/cassandra-unit/cassandra-unit-0.8.0.2.1/src/main/xsd/dataset.xsd)
This XSD can help you to create a valid Xml DataSet. CassandraUnit validate your DataSet with this XSD before getting data into it.

A description of all atributes you can set is available here :
[What can you set into a dataSet?] (What-can-you-set-into-a-dataSet)

Here is a skeleton of a DataSet :

	<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
	<keyspace xmlns="http://xml.dataset.cassandraunit.org">
		<name></name>
		<strategy></strategy>
		<replicationFactor></replicationFactor>
		<columnFamilies>
			<columnFamily>
				<name></name>
				<type></type>
				<keyType></keyType>
				<comparatorType></comparatorType>
				<defaultColumnValueType></defaultColumnValueType>
				<columnMetada>
					<name></name>
					<validationClass></validationClass>
					<indexType></indexType>
				</columnMetada>
				...
				<row>
					<key></key>
					<column>
						<name></name>
						<value></value>
					</column>
					...
					// or
					...
					<superColumn>
						<name></name>
						<column>
							<name></name>
							<value></value>
						</column>
						...
					</superColumn>
					...
				</row>
				...
			</columnFamily>
			...
		</columnFamilies>
	</keyspace>

In this skeleton you can see all the thing you can specify in a Json DataSet.
A lot of elements are optionals and work with default value.
Here is a description of theses elements  :
[What can you set into a dataSet?] (What-can-you-set-into-a-dataSet)

Here is an example of a simple xml dataSet : 

	<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
	<keyspace xmlns="http://xml.dataset.cassandraunit.org">
		<name>beautifulKeyspaceName</name>
		<columnFamilies>
			<columnFamily>
				<name>beautifulColumnFamilyName</name>
				<keyType>UTF8Type</keyType>
				<comparatorType>UTF8Type</comparatorType>
				<defaultColumnValueType>UTF8Type</defaultColumnValueType>
				<row>
					<key>key10</key>
					<column>
						<name>name11</name>
						<value>value11</value>
					</column>
					<column>
						<name>name12</name>
						<value>value12</value>
					</column>
				</row>
				<row>
					<key>key20</key>
					<column>
						<name>name21</name>
						<value>value21</value>
					</column>
				</row>
			</columnFamily>
			<columnFamily>
				<name>otherColumnFamilyName</name>
				<type>SUPER</type>
				<keyType>UTF8Type</keyType>
				<comparatorType>UTF8Type</comparatorType>
				<subComparatorType>UTF8Type</subComparatorType>
				<defaultColumnValueType>UTF8Type</defaultColumnValueType>
				<row>
					<key>key10</key>
					<superColumn>
						<name>supername110</name>
						<column>
							<name>name111</name>
							<value>value111</value>
						</column>
						<column>
							<name>name112</name>
							<value>value112</value>
						</column>
					</superColumn>
					<superColumn>
						<name>supername120</name>
						<column>
							<name>name121</name>
							<value>value121</value>
						</column>
						<column>
							<name>name122</name>
							<value>value122</value>
						</column>
					</superColumn>
				</row>
			</columnFamily>
		</columnFamilies>
	</keyspace>

And here a more complex example : 

	<?xml version="1.0" encoding="UTF-8" standalone="yes"?>
	<keyspace xmlns="http://xml.dataset.cassandraunit.org">
		<name>otherKeyspaceName</name>
		<strategy>org.apache.cassandra.locator.SimpleStrategy</strategy>
		<replicationFactor>1</replicationFactor>
		<columnFamilies>
			<columnFamily>
				<name>beautifulColumnFamilyName</name>
				<type>STANDARD</type>
				<keyType>UTF8Type</keyType>
				<comparatorType>LongType</comparatorType>
				<defaultColumnValueType>UTF8Type</defaultColumnValueType>
				<row>
					<key>key10</key>
					<column>
						<name>11</name>
						<value>value11</value>
					</column>
					<column>
						<name>12</name>
						<value>value12</value>
					</column>
				</row>
				<row>
					<key>key20</key>
					<column>
						<name>21</name>
						<value>uuid(13816710-1dd2-11b2-879a-782bcb80ff6a)</value>
					</column>
				</row>
			</columnFamily>
			<columnFamily>
				<name>otherBeautifulColumnFamilyName</name>
				<type>SUPER</type>
				<keyType>TimeUUIDType</keyType>
				<comparatorType>UTF8Type</comparatorType>
				<subComparatorType>LongType</subComparatorType>
				<defaultColumnValueType>UTF8Type</defaultColumnValueType>
				<row>
					<key>13816710-1dd2-11b2-879a-782bcb80ff6a</key>
					<superColumn>
						<name>name11</name>
						<column>
							<name>111</name>
							<value>value111</value>
						</column>
						<column>
							<name>112</name>
							<value>value112</value>
						</column>
					</superColumn>
					<superColumn>
						<name>name12</name>
						<column>
							<name>121</name>
							<value>value121</value>
						</column>
						<column>
							<name>122</name>
							<value>value122</value>
						</column>
					</superColumn>
				</row>
				<row>
					<key>13818e20-1dd2-11b2-879a-782bcb80ff6a</key>
					<superColumn>
						<name>name21</name>
						<column>
							<name>211</name>
							<value>value211</value>
						</column>
						<column>
							<name>212</name>
							<value>value212</value>
						</column>
					</superColumn>
					<superColumn>
						<name>name22</name>
						<column>
							<name>221</name>
							<value>value221</value>
						</column>
						<column>
							<name>222</name>
							<value>value222</value>
						</column>
					</superColumn>
					<superColumn>
						<name>name23</name>
						<column>
							<name>231</name>
							<value>integer(231)</value>
						</column>
					</superColumn>
				</row>
			</columnFamily>
			<columnFamily>
				<name>columnFamilyWithSecondaryIndex</name>
				<type>STANDARD</type>
				<keyType>UTF8Type</keyType>
				<comparatorType>UTF8Type</comparatorType>
				<defaultColumnValueType>UTF8Type</defaultColumnValueType>
				<columnMetadata>
					<name>firstName</name>
					<validationClass>UTF8Type</validationClass>
					<indexType>KEYS</indexType>
				</columnMetadata>
				<columnMetadata>
					<name>age</name>
					<validationClass>LongType</validationClass>
					<indexType>KEYS</indexType>
				</columnMetadata>
				<row>
					<key>key10</key>
					<column>
						<name>firstName</name>
						<value>Chuck</value>
					</column>
					<column>
						<name>age</name>
						<value>long(70)</value>
					</column>
				</row>
				<row>
					<key>key11</key>
					<column>
						<name>firstName</name>
						<value>me</value>
					</column>
					<column>
						<name>age</name>
						<value>long(30)</value>
					</column>
				</row>
			</columnFamily>
		</columnFamilies>
	</keyspace>