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

## `Insert` User / Users
```kotlin
INSERT INTO Users VALUES { 
    Users.name set "Lazie"  
    Users.age  set 1
}
```

## `Select` User / Users
```kotlin
SELECT * Users WHERE true
```


## `Update` Users / USers
```kotlin
UPDATE TABLE Users SET {
    Users.name to "Breimer"
} WHERE (Users.name equals "Lazie")
```

## `Delete` User / Users
```kotlin
DELETE * Users WHERE (Users.name equals userName)
```



