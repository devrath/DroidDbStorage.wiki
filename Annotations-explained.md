| **`Contents`** |
| -------------- |
| [`Annotations in Entity`](https://github.com/devrath/verbose-room-database/wiki/Annotations-explained#annotations-in-entity) |
| [`Annotations in Database`](https://github.com/devrath/verbose-room-database/wiki/Annotations-explained#annotations-in-database) |


***


## `Annotations in Entity`  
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

## `Annotations in Database`  

