Via annotation the base class adapts its functionality, and especially its methods, for the described behaviour.
Here we describe the methods that the base class introduces.

### Instance methods



### Class methods

#### `$obj->create($dictionary);`

This method allows to create new instance to the database.
Validation is performed for the data that `@dictionary` contains and new instance is returned on success.
Validation exception is thrown on failure of validation.
Also database exception can be thrown.

