| Contents |
| -------- |
| [**`Simple way`**](https://github.com/devrath/verbose-room-database/wiki/Defining-the-entity-relationship-in-room#simple-way) |
| [**`Complex way`**](https://github.com/devrath/verbose-room-database/wiki/Defining-the-entity-relationship-in-room#complex-way) |
| [**`Entity-relationship`**](https://github.com/devrath/verbose-room-database/wiki/Defining-the-entity-relationship-in-room#entity-relationship) |
| [**`Types of relationship`**](https://github.com/devrath/verbose-room-database/wiki/Defining-the-entity-relationship-in-room#types-of-relationship) |
| [**`Creating Helper Entities`**](https://github.com/devrath/verbose-room-database/wiki/Defining-the-entity-relationship-in-room#creating-helper-entities) |


### `Simple way` 
Previous simple ways were fetching data from one `table` or `entities`.

### `Complex way`
Moving forward, complex use cases arise and we want to get data from two or more entities, combine them and provide it to the user.
`Ex`: Assume we want to display a list of books but for each book, we want to display the genre. The genre is retrieved from a different table. Now the book and genre are combined and given to the user.

### `Entity-relationship`
Using the way of entity-relationship, we can combine one or many tables into a single table.

### `Types of relationship`

| Relationship Name | Description |
| ----------------- | ----------- |
| One to One relationship | One object of an entity will refer another object of an entity |
| One to Many relationship | One object of an entity will refer to many other objects of another entity |
| Many to Many relationship | Many objects of one entity will refer to many other objects of another entity |

### `Creating Helper Entities`
* Creating the helper entities enables us in making our work easier
* One such example here is, There is `book` class and there is `genre` class. We create the helper entity class naming `BookAndGenre`. Here And we are referring one to one relationship.
* Same example if we are referring to `one to many relationships`. We call it `BookByGenre`.

#### *`One to One Relationship`*

```kotlin
@Parcelize
data class BookAndGenre(
    @Embedded
    val book: Book,
    @Relation(parentColumn = "bookGenreId", entityColumn = "id")
    val genre: Genre
) : Parcelable
```
* `@Embeded` -> This allows you to build entities that are included or embedded in other entities. The `room` combines all the properties of book class along with the certain column which might be needed from the `genre` class.
* If you have nested objects, the Room will flatten into one big object.
* `@Relation` -> This allows linking between two keys from two tables. One from the parent table and the other from the child table.
* By this way we can combine the tables easily instead of making them in the abstraction layer.

#### *`One to Many Relationship`*
```kotlin
class BooksByGenre(
    @Embedded
    val genre: Genre,
    @Relation(parentColumn = "id", entityColumn = "bookGenreId")
    val books: List<Book>?
)
```
The resultant list will be based on matching the keys `bookGenreId` & `id` of each table. If no matching id's then we get t null value
