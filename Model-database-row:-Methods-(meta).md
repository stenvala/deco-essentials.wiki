Via annotation the base class adapts its functionality, and especially its methods, for the described behaviour.
Here we describe the methods that the base class under question introduces. 
When method name is created based on property name (and a prefix), suffix the prefix with UpperCamelCase property name. 
It is converted to match the lowerCamelCase convention.
Also, do not write the trailing underscore.

### Instance methods

#### Constructor

Object can be constructed as a null, without giving an argument, to be populated later if data is fetched other way or by giving the id of the object.
Id is always inherited from the base class.

### Instance methods

#### `$array = $obj->get();`

Returns all the properties modelling the database entity excluding ones that have annotation `@get = false` as dictionary.

#### `$value = $obj->get{Property}();`

Returns property's value if it is gettable. 
Make first letter uppercase.

#### `$obj->set($dictionary);`

Sets properties' values given in the dictionary if not denied by `@set = false`.
Annotation can be overridden internally via `DECOsetAll`

#### `$obj->set{Property}($value);`

Sets property's value if not denied by `@set = false`. 
Annotation can be overridden internally via `DECOset`

### Class methods

#### `$instance = $obj::create($dictionary);`

This method allows to create new instance to the database.
Validation is performed for the data that `@dictionary` contains and new instance is returned on success.
Validation exception is thrown on failure of validation.
Also database exception can be thrown.

#### `$value = $obj::databaseColumnToPropertyName($databaseColumn);`

Converts database column to variable name.

#### `$value = $obj::getTable();`

Returns table of the object.

#### `$annotation = getPropertyAnnotationsForForeignKeyReferringTo($table)`

Returns annotation of the property which refers to given table.

#### `$instance = $obj::initBy{ObjectProperty}($value);`

This method allows to initialize object with any property that is defined to be UNIQUE or PRIMARY KEY.
If other property is used for initialization, exception is thrown.
