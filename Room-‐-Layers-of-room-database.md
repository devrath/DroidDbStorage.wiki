<p align="center">
  <img width="440" height="310" src="https://github.com/devrath/verbose-room-database/blob/main/assets/room_architecture.png">
</p>

## **`Database`**
* We use the annotation `@database` to mark the class as a database class.
* This class will be an `abstract` class.
* This class extends `RoomDatabase` as its parent.
* This will be the access point for the underline connection.
* This class defines the `list of entities` and the `data class` objects in the database. 

## **`Entities`**
* We use the annotation `@entity` to mark the class as an entity class.
* For each entity, a row is created in the `database` to hold items.
* It represents the table within the database.

## **`DAO`**
* We use the annotation `@DAO` will mark the class as `data access object`.
* DAO is the main component of the room responsible to define the methods that access the database.
* They involve in getting the changes from the database and persist changes to the database.