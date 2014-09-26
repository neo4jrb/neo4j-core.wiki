### Query API

* [Neo4j::Session#query](http://neo4jrb.github.io/neo4j-core/doc/Neo4j/Session#query-instance_method)
* [Neo4j::Query](http://neo4jrb.github.io/neo4j-core/doc/Neo4j/Core/Query.html)

### Query with Strings

Example

```ruby
n = Neo4j::Session.current.query("MATCH (n) WHERE ID(n) = #{n.neo_id} RETURN n").first.n
```

with params:

```ruby
n = Neo4j::Session.current.query("MATCH (n) WHERE ID(n) = {foobar} RETURN n", foobar: n.neo_id).first.n
```

### Cypher DSL API

* [`query.break`](http://neo4jrb.github.io/neo4j-core/doc/Neo4j/Core/Query.html#break-instance_method)
* [`query.create`](http://neo4jrb.github.io/neo4j-core/doc/Neo4j/Core/Query.html#create-instance_method)
* [`query.delete`](http://neo4jrb.github.io/neo4j-core/doc/Neo4j/Core/Query.html#delete-instance_method)
* [`query.exec`](http://neo4jrb.github.io/neo4j-core/doc/Neo4j/Core/Query.html#exec-instance_method)
* [`query.match`](http://neo4jrb.github.io/neo4j-core/doc/Neo4j/Core/Query.html#match-instance_method)
* [`query.on_create_set`](http://neo4jrb.github.io/neo4j-core/doc/Neo4j/Core/Query.html#on_create_set-instance_method)
* [`query.on_match_set`](http://neo4jrb.github.io/neo4j-core/doc/Neo4j/Core/Query.html#on_match_set-instance_method)
* [`query.optional_match`](http://neo4jrb.github.io/neo4j-core/doc/Neo4j/Core/Query.html#optional_match-instance_method)
* [`query.order_by`](http://neo4jrb.github.io/neo4j-core/doc/Neo4j/Core/Query.html#order_by-instance_method)
* [`query.params`](http://neo4jrb.github.io/neo4j-core/doc/Neo4j/Core/Query.html#params-instance_method)
* [`query.pluck`](http://neo4jrb.github.io/neo4j-core/doc/Neo4j/Core/Query.html#pluck-instance_method)
* [`query.remove`](http://neo4jrb.github.io/neo4j-core/doc/Neo4j/Core/Query.html#remove-instance_method)
* [`query.return`](http://neo4jrb.github.io/neo4j-core/doc/Neo4j/Core/Query.html#return-instance_method)
* [`query.set`](http://neo4jrb.github.io/neo4j-core/doc/Neo4j/Core/Query.html#set-instance_method)
* [`query.set_props`](http://neo4jrb.github.io/neo4j-core/doc/Neo4j/Core/Query.html#set_props-instance_method)
* [`query.skip`](http://neo4jrb.github.io/neo4j-core/doc/Neo4j/Core/Query.html#skip-instance_method)
* [`query.start`](http://neo4jrb.github.io/neo4j-core/doc/Neo4j/Core/Query.html#start-instance_method)
* [`query.to_cypher`](http://neo4jrb.github.io/neo4j-core/doc/Neo4j/Core/Query.html#to_cypher-instance_method)
* [`query.union_cypher`](http://neo4jrb.github.io/neo4j-core/doc/Neo4j/Core/Query.html#union_cypher-instance_method)
* [`query.using`](http://neo4jrb.github.io/neo4j-core/doc/Neo4j/Core/Query.html#using-instance_method)
* [`query.where`](http://neo4jrb.github.io/neo4j-core/doc/Neo4j/Core/Query.html#where-instance_method)
* [`query.with`](http://neo4jrb.github.io/neo4j-core/doc/Neo4j/Core/Query.html#with-instance_method)


### Examples

Examples using queries as strings:

```ruby
# same as Neo4j::Session.current.query
Neo4j::Session.query.create(n: Label: {mydata: 'Hello'}).exec

# With cypher parameters
Neo4j::Session.query.start(n: "node({a_parameter})").params(a_parameter: 0).pluck("ID(n)").first
```

Example of chained queries:

```ruby
query = Neo4j::Session.query.match(n: :person) # Returns a Query object
 

query.return(:n) # Also returns a Query object

query.return(:n).to_a # Returns an array of result rows as Structs (i.e. [<struct n=Node>, etc...])

query.pluck(:n) # Returns an array of nodes

query.return(n: [:name, :age]) # => [<struct name='Brian', age=33>, etc...]

query.where(name: /kalle.*/)

query.order(n: {name: :desc, age: :asc}).skip(5).limit(4) # sorting and skip and limit the result

query.match('n-[:friends]->o').where(o: {age: 42}, n: {age: 1})

query.match('n-[f:friends]->o').pluck(:f) # [<Relationship>, etc..]

```
