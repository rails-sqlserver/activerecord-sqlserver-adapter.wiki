**The latest 4.1 and 4.2 adapters have built in support for Rails UUID support.***

Since [this commit](https://github.com/rails-sqlserver/activerecord-sqlserver-adapter/commit/eb0dea1a9c401d2d0960fdacdfe8d0423d4faf1c), we fully support GUID as primary keys. It is easy to get back GUID's for existing records as your identity columns. However, you will have to setup a few model callbacks if you want to set the identity when a record is being created. In this example below the [guid_field] is the GUID column type. We are setting it to be the #id column and when new records are created, setting the string ID.

```ruby
class SqlServerEdgeSchema < ActiveRecord::Base
  
  set_primary_key :guid_field
  before_create :set_guid_column
  
  protected
  
  def set_guid_column
    self[:guid_field] ||= connection.newid_function
  end
  
end
```

## Related Information
* [Rails Core Group - UUID Primary Keys For ActiveRecord](https://groups.google.com/forum/?fromgroups#!topic/rubyonrails-core/uvgu6B7ANuM)
* [No SQL Server System Function For Unique Identifiers](http://blog.sqlauthority.com/2007/03/25/sql-server-identity-vs-scope_identity-vs-ident_current-retrieve-last-inserted-identity-of-record/)