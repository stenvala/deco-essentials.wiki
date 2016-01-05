To create descriptively a database object, one defines the object properties and then the generic meta-programmed implementation is inherited automatically from the base class. The properties are defined by annotations. This page is about database based objects modelling single row.

### Rules

Properties modelling a column 
* are protected 
* use the same name as database column
* ends with underscore e.g. `$givenName_`

### Annotation

Properties are annotated te define their database existence and validation.

```
  /**
   * @type: enum (integer,string,timestamp)
   * @validation: dictionary {empty} minLength: integer; maxLength: integer; deny: php-regex; require: php-regex; email: boolean {false}
   * @index: boolean {false}
   * @unique: boolean {false}
   * @notNull: boolean {false}
   * @references: dictionary {empty} table: string; column: string; onUpdate: string; onDelete: string;
   * @set: boolean {true}
   * @get: boolean {true}
   * @default: value {null}
   * @onUpdate: value {do nothing}
   */
```

#### `@type`

Tells