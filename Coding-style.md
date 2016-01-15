Rules

* Namespaces follow directory structure
* Only classes are allowed (except scripts), encapsulate functions into static methods
* Class name is file name
* Use UpperCamelCase for class names
* The name of the class modelling a table in a database is the same as table's name, hence table names follow UpperCamelCase, this can be overridden with `@tableName` annotation
* Tables are not automatically prefixed
* Use lowerCamelCase for properties, variables, methods, annotations and script names
* Write reserved words in database queries with CAPITAL LETTERS
* Use CAPITAL_LETTERS in class constants
* Methods where `__call` and `__callStatic` redirect to are prefixed with DECO
* Write methods in classes in logical order that make it easy to read the class. However, start with constructor.
