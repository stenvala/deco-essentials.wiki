Each class defines single database object and is inherited from a meta-programmed base class which brings the basic functionality to the object via the annotations.

MariaDB based objects are inherited from `\mcc\essentials\abstracts\database\TableRowInMariaDB`.

### Annotation

If a class does not represent a database object but is an increment to it and has an ancestor that is a database class, one annotates the class with `@noTable: true`. 
Default value is `false`.

If does not want to use the class name as the table name, one can define other table name as `@table: customTableName`.