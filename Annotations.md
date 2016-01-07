Here we define conventions about using annotations. 
They can be of three types

* Single Value 
* Dictionary (inited as `@annotation: key1: value1; key2: values;`)
* Array (inited as `@annotation: value1, value2, value3`)

Values are type converted in following way: 

* `true` and `false` strings are converted to booleans
* integers are converted to integers
* all the others are strings

Annotations can be continued to the next row by starting the row with `\\:`, for example:

```
   * @values: DELETE, GET, POST
   * \\: PUT
```