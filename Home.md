Welcome to the deco wiki!

Deco framework and the wiki are results of my scientific project on defining the declarative programming paradigm to database modelling, service layer and REST API implementation. 
To demonstrate the key ideas, I decided to make it a framework for implementing applications based on these principles. 
The underlying database is MariaDB, but I have a goal to extend it to Neo4j. 
The documentation (i.e. this wiki) is written with SQL-like databases in mind. 
Thus, row can be as well node and column a property in the future. 
The REST API is built on top of [SLIM Framework](http://www.slimframework.com/), but to use it, you don't need to know how to use SLIM Framework - at least for basic usage.

For the programming language I selected php. 
It is suitable for this approach due to the magic methods and weak typing which together enable high level of generics - or meta programming.
Also, [Reflection](http://php.net/manual/en/book.reflection.php) enables access to create another layer of generics via annotating code.
In deco code annotating is utilized to describe common behaviour.

See how to
* [Create by descriptive programming an object that models a row in a database](Model database row)