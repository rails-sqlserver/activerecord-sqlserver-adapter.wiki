If you need to list out all of the tables in a particular database, you can use the [tables()](https://github.com/rails-sqlserver/activerecord-sqlserver-adapter/blob/master/lib/active_record/connection_adapters/sqlserver/schema_statements.rb#L10) convenience method.

```ruby
# Returns an array of table names
ActiveRecord::Base.connection.tables
# => [...]
```

One thing to note is that if you use `ActiveRecord::ConnectionAdapters::SQLServerAdapter.lowercase_schema_reflection = true` then the table names returned will all be lowercased as well. So a table named `DirectoryMonitor` becomes `directorymonitor`. Also, when using `table_exists?` you'll need to pass the lowercased version as well.