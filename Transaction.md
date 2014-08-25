## Transactions

### API

[Neo4j::Transaction](http://andreasronge.github.io/neo4j-core/doc/Neo4j/Transaction.html)


### Examples

By default each Neo4j operation is wrapped in an transaction.
If you want to execute several operation in one operation you can use the `Neo4j::Transaction` class, example:

```ruby
Neo4j::Transaction.run do
  n = Neo4j::Node.create(name: 'kalle')
  n[:age] = 42
end
```

Rollback occurs if an exception is thrown, or the failure method is called on the transaction.

E.g.

```ruby
Neo4j::Transaction.run do |tx|
  n = Neo4j::Node.create(name: 'kalle')
  tx.failure # all operations inside this tx will be rollbacked
  n[:age] = 42
end

```

### Notice

There are some limitations when using the Neo4j Server. It is not possible to use the query api inside a transaction using the neo4j server. Also, simple operations like `Neo4j::Node#rels` will also not work since it requires a neo4j cypher query. However, simple queries returning properties will work inside a transaction for the Neo4j server. There are no limitations using the neo4j embedded database.
