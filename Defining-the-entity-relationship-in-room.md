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
* Same example if we are referring one to many relationships. We call it `BookByGenre`.