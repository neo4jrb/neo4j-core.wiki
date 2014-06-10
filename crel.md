**_ATTENTION: THIS IS A PROPOSED API WHICH IS NOT YET IMPLEMENTED_**

Crel is an API for building [http://www.neo4j.org/learn/cypher](Cypher) queries.  Heavily inspired by the [http://github.com/rails/arel](arel) gem, crel provides a Query class which represents a single cypher query.  Using a crel Query object you can execute the query, generate a cypher query string, or build a new Query object with an addition/modification.


A fresh query object will represent an empty query string

    Query.new # ''

Execute a query with

    session.query(Query.new)

or

    Query.new.query(session)


Queries have chaining methods which parallel cypher clauses and which return another query object which represents the first query with the new clause added or updated

    Query.new.match('q: Person')  # MATCH (q: Person)  

In addition to string syntax, the match method takes a hash syntax which will be used to build the query string

    Query.new.match(q: Person)               # MATCH (q:Person {age: 30}) // label comes from value.class.name?  Maybe looks for .cypher_label definition first?
    Query.new.match(q: 'Person {age: 30}')   # MATCH (q:Person {age: 30})
    Query.new.match(q: {Person: {age: 30}})  # MATCH (q:Person {age: 30})

For now, if you need to build patterns to match a subgraph, you should use a string

    Query.new.match('(q:Person)--(r:Person)')

For WHERE clauses you can likewise use a string:

    Query.new.match(q: Person).where('q.age > 30')                                    # MATCH (q:Person) WHERE (q.age > 30)

or a hash

    Query.new.match(q: Person).where(q: {name: 'Jimmy'})                              # MATCH (q:Person) WHERE (q.name = 'Jimmy')

You can compose them together

    Query.new.match(q: Person).where(q: {favorite_color: 'blue'}).where('q.age > 30') # MATCH (q:Person) WHERE (q.favorite_color = 'blue') AND (q.age > 30)

# Other clauses

START

    Query.new.start(r: 'node:nodes(name = "Jimmy")')
    Query.new.start('r=node:nodes(name = "Jimmy")')

RETURN

    Query.new.match(q: Person).return('q.name, q.age')
    Query.new.match(q: Person).return(q: [:name, :age])

LIMIT and SKIP

    Query.new.match(q: Person).return(q: [:name]).limit(2).skip(5)

UNION

    Query.new.match(q: Person).union(Query.new.match(d: Dog)) # MATCH (q:Person) UNION MATCH (d: Dog)

CREATE

    Query.new.create(':Person')                                       # CREATE (:Person)
    Query.new.create(age: 41, height: 70)                            # CREATE ( {age: 41, height: 70})
    Query.new.create(Person: {age: 41, height: 70})                  # CREATE (:Person {age: 41, height: 70})
    Query.new.create(q: {Person: {age: 41, height: 70}}).return(:q)  # CREATE (q:Person {age: 41, height 70}) RETURN q

MERGE

Works the same as CREATE except for on_create and on_match

    Query.new.merge(keanu: Person: { name: 'Keanu Reeves' }).on_create('SET keanu.created = timestamp()')
    Query.new.merge(keanu: Person: { name: 'Keanu Reeves' }).on_match('SET keanu.found = TRUE')


Other Notes

You can return the cypher query string by calling #to_cypher

    Query.new.match(:Person).to_cypher # => "MATCH (:Person)"

A parser option can be passed to Query initialization to set the parser version per-query

    Query.new(parser: 1.9) # CYPHER 1.9


You can build a new query from two queries

    Query.new.match(q: Person) & Query.new.match(d: Dog) # MATCH (q:Person), (d: Dog)


Using the with clause causes subsequent calls to create new clauses rather than merge with exsiting clauses

    Query.new.match(n: {name: 'Anders'}).with(:m).order_by(m: {name: :desc}).limit(1).match('(m)--(o)').return('o.name')

Builds the following query:

    MATCH (n { name: "Anders" })--(m)
    WITH m
    ORDER BY m.name DESC LIMIT 1
    MATCH (m)--(o)
    RETURN o.name

