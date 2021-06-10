| **`Contents`** |
| -------------- |
| [`Entity class`](https://github.com/devrath/verbose-room-database/wiki/Layered-blocks-explained#entity-class) |
| [`Database class`](https://github.com/devrath/verbose-room-database/wiki/Layered-blocks-explained#database-class) |
| [`DAO class`](https://github.com/devrath/verbose-room-database/wiki/Layered-blocks-explained-using-code#dao-class) |


***


## `Entity class`  

* With the `@Entity`, we can provide the name for the table. 
* `@PrimaryKey` is the unique name provided to one column of a table. The primary key also helps in differentiating every object in the database.
* With `@ColumnInfo` We can also provide a custom name for the column so that the table is created with that name.

***

## `Database class`  

* Here we define the database version of the database
* `@Database` annotation is used for our class ( w.k.r - our database class extends room database). The annotation accepts two params 
  * Array of entity classes that we define.
  * Version code for the database is added in this param.
* If we don't use coroutines then we need to explicitly need to mention the `allowMainThreadQueries` thread because room by default cannot run in the `main `thread.
* We define a function that returns the instance of this class.
* Then we add it in the application class and mention to access by lazy loading 

## `DAO class`  
* `DAO` class is an `interface` class that has a set of `abstract` methods. 
* Each abstract method signifies an operation for the database.
* The interface is annotated with `@Dao`.
* Abstract method to be a `suspend` method to be used in coroutines.
* We can mention `@Query` and define a custom query on that abstract method.
* We can mention `@Insert`, `@Update`, `@Delete` and define respective operations for the room database.
* If we use `@Insert`, we have an option to mention a strategy to replace the row if an existing row is already added.
* Add an `abstract` method in the database class we defined earlier that has the return type to the `DAO's` we defined.

