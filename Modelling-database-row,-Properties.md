Properties modelling a column 
* are protected 
* use the same name as database column
* are declared via annotating the property
* are by default all protected properties with annotation `@type`, but not those with annotation `@nodb: true`

### Annotation

Below is the list of all available annotations and below that their descriptions

```
  /**
   * @autoIncrement: boolean {false}
   * @default: value {null}
   * @extends: array of strings or string to array
   * @get: boolean {true}
   * @index: boolean {false}
   * @inherits: boolean {true}
   * @notNull: boolean {false}
   * @onUpdate: value {do nothing}
   * @primaryKey: boolean {false}
   * @references: dictionary {empty} table: string; 
   * \\: column: string; onUpdate: string; onDelete: string; 
   * \\: allowNull: bool {false}
   * @set: boolean {true}
   * @type: enum (enum,integer,string,timestamp)
   * @unique: boolean {false}
   * @validation: dictionary {empty} minLength: integer; 
   * \\: maxLength: integer; minValue: integer; maxValue: integer;
   * \\: deny: php-regex; require: php-regex; 
   * \\: email: boolean {false}
   * @values: array of values
   */
```

#### `@autoIncrement`

Add AUTO_INCREMENT attribute to property

#### `@default`

Default value, if value is not given

#### `@extends`

Can be used when some property from the parent object is extended and not overridden, for example if there is a property of type enum, one can define additional allowed values with `@values` in the child class and then tell to extend values by `@extends: values`. If `@extends` is given all the other properties are inherited excluding those of `private` properties in parent class.

#### `@get`

Is automatic getter implemented. This would be called then
```
$object->getColumnName();
```

#### `@index`

Is database index column

#### `@inherits`

If parent class has the same property, public and protected annotations are inherited from parent's property's annotations. 
Parent class properties are overridden by default unless annotation `@extends` is used. 
If `@extends` is used, it is not needed to have annotation `@inherits`.

#### `@notNull`

Don't allow to be null in database

#### `@onUpdate`

What to do on updating the given object (any other row)

#### `@primaryKey`

Add PRIMARY KEY attribute to property

#### `@references`

If column is a foreign key then it is defined with this

#### `@replaces`

If annotation replaces by level annotation in class hierarcy. 
Define which annotations are replaced with a list or a single string.

#### `@set`

Is automatic setter implemented. This would be called then
```
$object->setColumnName($value);
```
Validation is performed in setter and exception is thrown if it fails

#### `@type`

Variable type, select from the list of available types

#### `@unique`

Is unique in database in this kind of objects

#### `@validation`

Instructions for performing the validation.

##### `@minLength`

Minimum length for string

##### `@maxLength`

Maximum length for string, if given the string will be in MariaDB varchar of this length, otherwise it will be text

##### `@deny`

If the value as a string matches this regular expression, it is not allowed

##### `@require`

If the value as a string doesn't match this regular expression, it is not allowed