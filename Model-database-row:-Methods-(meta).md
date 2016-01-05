Via annotation the base class adapts its functionality, and especially its methods, for the described behaviour.
Here we describe the methods that the base class introduces. 
When method name is created based on property name (and a prefix), suffix the prefix with UpperCamelCase property name. 
It is converted to match the lowerCamelCase convention.
Also, do not write the trailing underscore.

### Instance methods

#### Constructor

Object can be constructed as a null, without giving an argument, to be populated later if data is fetched other way or by giving the id of the object.
Id is always inherited from the base class.

### Class methods

#### `$instance = $obj::create($dictionary);`

This method allows to create new instance to the database.
Validation is performed for the data that `@dictionary` contains and new instance is returned on success.
Validation exception is thrown on failure of validation.
Also database exception can be thrown.

#### `$instance = $obj::initBy{ObjectProperty}($value);`

This method allows to initialize object with any property that is defined to be UNIQUE or PRIMARY KEY.
If other property is used for initialization, exception is thrown.
