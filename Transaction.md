## Transactions

### API

* [Neo4j::Transaction class](http://andreasronge.github.io/neo4j-core/doc/Neo4j/Transaction.html)
* [Neo4j::Transaction instance](http://andreasronge.github.io/neo4j-core/doc/Neo4j/Transaction/Instance.html)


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

Alternatively, you can start a transaction by calling `Neo4j::Transaction.new`. Be aware that if you do this, it will not close automatically and will not catch errors, so you will need to handle this manually. This is useful if you want to rescue a specific error and have additional logic to be performed in the event of a failure.

```ruby
begin
  tx = Neo4j::Transaction.new
  # your code
rescue MyErrorClass
  tx.failure # if you so desire
ensure
  tx.close
end
```

### Limitations

* ~~The query api (example `Neo4j::Session.query`, `Person.where`, or `a_person.friends`) can only return properties because limitations in the Neo4j Server Rest API. However, this works in the embedded db, see [issue 440](https://github.com/andreasronge/neo4j/issues/440)~~ Corrected with release 3.0.1. Neo4j-core has full support for the transactional endpoint.
* Transactions are thread confined and can be nested as ["flat nested transactions"](http://docs.neo4j.org/chunked/milestone/transactions-interaction.html)
