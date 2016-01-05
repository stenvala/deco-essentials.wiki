To create descriptively a database object, one defines the object properties and then the generic meta-programmed implementation is inherited automatically from the base class. The properties are defined by annotations. This page is about database based objects modelling single row.

### Rules

Properties modelling a column 
* are protected 
* use the same name as database column
* ends with underscore e.g. `$givenName_`

### Annotation

Properties are annotated to define their database existence and validation.
Order of annotations does not matter.

```
  /**
   * @default: value {null}
   * @get: boolean {true}
   * @index: boolean {false}
   * @notNull: boolean {false}
   * @onUpdate: value {do nothing}
   * @references: dictionary {empty} table: string; column: string; onUpdate: string; onDelete: string;
   * @set: boolean {true}
   * @type: enum (integer,string,timestamp)
   * @unique: boolean {false}
   * @validation: dictionary {empty} minLength: integer; maxLength: integer; deny: php-regex; require: php-regex; email: boolean {false}
   */
```

#### `@default`

Default value, if value is not given

#### `@get`

Is automatic getter implemented. This would be called then
```
$object->getColumnName();
```

#### `@index`

Is database index column

#### `@notNull`

Don't allow to be null in database

#### `@onUpdate`

What to do on updating the given object (any other row)

#### `@references`

If column is a foreign key then it is defined with this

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



