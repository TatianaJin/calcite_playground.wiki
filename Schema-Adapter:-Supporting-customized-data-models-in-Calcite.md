I would like to start from adapters since they are used to represent (and interpret) data. For distributed computing I always find only two issues are interesting (data abstraction and layout, and computation model), where data definitely are the most fundamental.

## Why we want an adapter?

> A schema adapter allows Calcite to read particular kinds of data, presenting the data as tables within a schema

ʕ•ᴥ•ʔ We can translate records (computation results) of various data formats into table records which Calcite can understand and use in query evaluation.


## Basics: Model, Schema and Table

1. Model file: Provides metadata of the data model
Calcite uses JSON file to specify the model, e.g. [toy model](https://github.com/TatianaJin/calcite_playground/blob/master/src/main/resources/test_model.json)

2. `SchemaFactory`: Instantiates custom schema
	1. Implements the interface `org.apache.calcite.schema.SchemaFactory` 
	2. Usually specified in the model file to power a custom schema ("factory": XXXSchemaFactory)

2. `TableFactory`: Instantiates custom tables (e.g. [PartsTableFactory](https://github.com/TatianaJin/calcite_playground/blob/master/src/main/java/org/tatiana/calcite/playground/data/PartsTableFactory.java))
	1. Implements the interface `org.apache.calcite.schema.TableFactory`
	2. Usually specified in the model file (under a default schema) to instantiate custom tables ("factory": PartsTableFactory)

3. Schema: Produces a list of tables
	1. Implement a schema by extending `org.apache.calcite.schema.impl.AbstractSchema`
	```
	 The schema has no tables unless you override getTableMap()
	 The schema has no functions unless you override getFunctionMultimap()
	 The schema has no sub-schemas unless you override getSubSchemaMap()
	 The schema is mutable unless you override isMutable()
	 The name and parent schema are as specified in the constructor arguments.
	 ```
	_What are the name and the parent schema used for?_
	
	The two attributes can be used to form an expression to reference this schema in generated codes

4. Table: Provides iterators over records (e.g. [PartsTable](https://github.com/TatianaJin/calcite_playground/blob/master/src/main/java/org/tatiana/calcite/playground/data/PartsTable.java))
	1. Implement the interface `org.apache.calcite.schema.Table`, or extends `org.apache.calcite.schema.impl.AbstractTable` for a quick start
	2. The simplest: The `ScannableTable` interface
		1. Implement the `scan()` method to return an enumerator over the rows in the table
		2. The `Enumerator` interface: current(), moveNext(), reset(), close()

## TODO: More about tables, views and optimizer rules.
