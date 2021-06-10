| **`Contents`** |
| -------------- |
| [`Entity class`](https://github.com/devrath/verbose-room-database/wiki/Annotations-explained#annotations-in-entity) |
| [`Database class`](https://github.com/devrath/verbose-room-database/wiki/Annotations-explained#annotations-in-database) |


***


## `Entity class`  
* `@Entity`
* `@PrimaryKey`
* `@ColumnInfo`

```kotlin
@Parcelize
@Entity(tableName = "books")
class Book(
    @PrimaryKey
    val id: String = UUID.randomUUID().toString(),
    val name: String,
    val description: String,
    @ColumnInfo(name = "bookGenreId")
    val genreId: String
) : Parcelable
```
* With the `@Entity`, we can provide the name for the table. 
* `@PrimaryKey` is the unique name provided to one column of a table. The primary key also helps in differentiating every object in the database.
* With `@ColumnInfo` We can also provide a custom name for the column so that the table is created with that name.

***

## `Database class`  

* Here we define the database version of the database
* `@Database` annotation is used for our class ( w.k.r - our database class extends room database). The annotation accepts two params 
  * Array of entity classes that we define.
  * Version code for the database is added in this param.
