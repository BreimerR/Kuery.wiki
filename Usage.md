## Adding To Your Project

## Creating a Table
Create a class that holds values from the database.

```kotlin
data class User(val name: String, val age: Int)
```

Create a Table class that describes your table.

```kotlin

object Users :  Entity<User>{
    
    val id = int("id", primary = true)
    val name = string("name")
    val age = int("id", default = 0)

    override fun getEntityName() = "users"

}
```

Now you can create your SQL statement

```kotlin
CREATE TABLE Users
```

## ***Insert***

## ***Select***

## ***Update***

## ***Delete***



