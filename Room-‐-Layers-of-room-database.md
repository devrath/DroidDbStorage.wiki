<div align="center">

| **Contents** |
| ------------ |
| [Block diagram](https://github.com/devrath/DroidDbStorage/wiki/Room-%E2%80%90-Layers-of-room-database#block-diagram) |
| [Classes Involved](https://github.com/devrath/DroidDbStorage/wiki/Room-%E2%80%90-Layers-of-room-database#classes-involved) |
| [How the classes involved interact with each other](https://github.com/devrath/DroidDbStorage/wiki/Room-%E2%80%90-Layers-of-room-database#how-the-classes-involved-interact-with-each-other) |

</div>

## `Block diagram`
<p align="center">
  <img width="440" height="310" src="https://github.com/devrath/verbose-room-database/blob/main/assets/room_architecture.png">
</p>

## `Classes Involved`

### **`Database`**
* We use the annotation `@database` to mark the class as a database class.
* This class will be an `abstract` class.
* This class extends `RoomDatabase` as its parent.
* This will be the access point for the underline connection.
* This class defines the `list of entities` and the `data class` objects in the database. 

### **`Entities`**
* We use the annotation `@entity` to mark the class as an entity class.
* For each entity, a row is created in the `database` to hold items.
* It represents the table within the database.

### **`DAO`**
* We use the annotation `@DAO` will mark the class as `data access object`.
* DAO is the main component of the room responsible for defining the methods that access the database.
* They are involved in getting the changes from the database and persist changes to the database.

## `How the classes involved interact with each other`

<div align="center">

![Untitled Diagram drawio](https://github.com/devrath/DroidDbStorage/assets/1456191/869f0e6c-caec-4e35-b12f-b1b5c36d5e9b)

</div>

* The `user(Android application)` requests data. 
* Data requested from the App to `DAO` layer.
* The `DAO` layer takes responsibility to `get`/`send` the data `from`/`to` the `database`.
* The `DAO` uses `entities` for this purpose to achieve this. 


