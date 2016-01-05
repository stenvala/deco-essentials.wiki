This is a result of my scientific project on defining the descriptive programming paradigm to database modelling and REST API implementation. 
To demonstrate the key ideas, I decided to make it a framework for implementing applications based on these principles. 
The underlying database can be Neo4j or MariaDB, or MySQL in most of the cases. 
However, the documentation (i.e. this wiki) is written with SQL-like databases in mind. 
Thus, row can be as well node and column a property. 
The descriptive REST API is built on top of [SLIM Framework](http://www.slimframework.com/).

For the programming language I selected php. 
It is suitable for this approach due to the magic methods and weak typing which together enable high level of generics - or meta programming.
Also, [Reflection](http://php.net/manual/en/book.reflection.php) enables access to create another layer of generics via annotating code.

See how to
* [Create by descriptive programming an object that models a row in a database](wiki/Model database row)