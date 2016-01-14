Rules

* Namespaces follow directory structure
* Only classes are allowed (except in scripts), encapsulate functions into static methods
* Class name is file name
* UpperCamelCase for class names
* The name of the class modelling a table in a database is the same as table's name, hence table names follow UpperCamelCase
* Tables are not prefixed (nor suffixed, unless you use suffixes in class names)
* lowerCamelCase for properties, variables, methods, annotations and script names
* Write reserved words in database queries with CAPITAL LETTERS

Order of method introduction in classes

* `__construct`
* public
* public static
* protected
* protected static
* private
* private static
* `__call`
* protected DECO*
* private DECO*
* `__callStatic`
* protected DECO*
* private DECO*

N.B. Methods where `__call` and `__callStatic` redirect to are prefixed with DECO
