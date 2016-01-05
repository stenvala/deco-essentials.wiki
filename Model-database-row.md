To create descriptively a database object, one defines the object properties and then the generic meta-programmed implementation is inherited automatically from the base class. The properties are defined by annotations. This page is about database based objects modelling single row.

### Rules

Properties modelling a column 
* are protected 
* use the same name as database column
* ends with underscore e.g. `$givenName_`

### Annotation

Properties are annotated te define their database existence and to define their validation

```
  /**
   * @type: string
   * @validation: minLength: 2; maxLength: 20; deny: \s;
   * @index: true
   * @unique: true
   * @notNull: true   
   */

```