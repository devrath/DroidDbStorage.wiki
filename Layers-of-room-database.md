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
