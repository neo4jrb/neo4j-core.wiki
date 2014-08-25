## Creating Nodes

### API


[Neo4j::Node](http://andreasronge.github.io/neo4j-core/doc/Neo4j/Node.html)


### Examples

Example, create a node with one property (`name` = `andreas`) with two labels `red` and `green`

```ruby
  node = Neo4j::Node.create({name: 'andreas'}, :red, :green)
  puts "Created node #{node[:name]} with labels #{node.labels.map(&:name).join(', ')}"
```

Setting properties

```ruby
  node = Neo4j::Node.create({name: 'andreas'}, red, :green)
  node[:name] = 'changed name' # changes immediately one property
  node[:name] # => 'changed name'
  node.props # => {name: 'changed name'}
  node.props={ foo: 42}  # replace all properties
  node.update_props( bar: 42) # keeps old properties (unlike #props=) update with given hash
```

Notice, nodes will be indexed based on which labels they have.