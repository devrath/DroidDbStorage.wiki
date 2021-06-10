## **``Step-1``** 
  * Define an `interface` class that has methods that return the data in each `abstract methods` of `DAO`
```kotlin
interface LibrarianRepository {
  suspend fun addBook(book: Book)
  suspend fun getBooks(): List<BookAndGenre>
  . . . . . . . . . . . . . . . . . . . . 
  . . . . . other methods . . . . . . . . 
  . . . . . . . . . . . . . . . . . . . . 
}
```
## **``Step-2``** 
  * Implement this method in a `class` and `override the methods of the `interface`.
  * In the `constructor` of the class have the parameters of the `DAO's`.
  
## **``Step-3``** 
  * Initialise this class in the application class or any part of the app lazily so we have access to the methods implemented
```kotlin 
val repository: LibrarianRepository by lazy {
      LibrarianRepositoryImpl(
          database.bookDao(),
          database.genreDao(),
          database.readingListDao(),
          database.reviewDao()
      )
}
```

## Summarizing 😄  
* Now with the instance in the application class of the repository we can access the overridden methods 
* That method will access the DAO
* DAO further will access the data from the database and get the data 