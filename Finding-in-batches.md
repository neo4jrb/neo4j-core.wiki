### Finding in Batches

When you have many nodes to query but you don't want to load them all into memory at once, the `find_in_batches` and `find_each` methods are provided on the Query class.

```ruby
query = Query.new.match(user: :User).return(:user)

query.find_in_batches(:user, :uuid, batch_size: 500) do |batch|
  puts "User batch names: #{batch.map(&:user).map(&:name)}"
end

query.find_each(:user, :uuid, :batch_size: 500) do |result|
  puts "User name: #{result.user.name}"
end
```

Both `find_in_batches` and `find_each` make queries for up to `batch_size` records at a time.  The `batch_size` option is optional and the default is `1000`