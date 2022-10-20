# References
## Get reference
To get a reference of a database object you call the function `.ref()`, It allows 2 types of parameters:
* String : Path of reference - ("test/testobject")
* varargs String : String arguments that make the path - ("test", "testobject")

```kotlin
import firebase.Firebase.Database.Companion.ref

database.ref("test", "testobject") //This returns the database reference
```

## Get child from reference
To get a child from the reference you call the function `.child()` on a reference object, It allows 2 types of parameters
* String : Path of reference - ("test/testobject")
* varargs String : String arguments that make the path - ("test", "testobject")

```kotlin
import firebase.Firebase.Database.Companion.ref
import firebase.Firebase.Database.Companion.child

database.ref("test", "testobject").child("testchild")
```

# Database documents

## Get single document
To get a single document create a reference of the object and call the function `.get()` on the reference.
To read the document from the snapshot use the `.val` function on the snapshot

```kotlin
import firebase.Firebase.Database.Companion.ref
import firebase.Firebase.Database.Companion.get

database.ref("test", "location").get().then { snapshot ->
    snapshot.value() // Do something wit the document snapshot
}.catch { 
    // Do something with the error
}
```

## Get multiple documents
To get a multiple documents create a reference of the object that contains the documents and call the function `.get()` on the reference.
To read the documents from the snapshot use the `.forEach{}` function on the snapshot

```kotlin
import firebase.Firebase.Database.Companion.ref
import firebase.Firebase.Database.Companion.get
import firebase.wrappers.database.classes.core.forEach

database.ref("test", "location").get().then { snapshot ->
    snapshot.forEach{
        // Do something wit the document
    }
}.catch { 
    // Do something with the error
}
```

## Set a document
To set a document in the database first create a reference to the object.
Then call the `.set<dynamic> {}` function on it
set the type of the kotlin version of the object or leave it as dynamic to have uncontrolled input

```kotlin
import firebase.Firebase.Database.Companion.ref
import firebase.Firebase.Database.Companion.set

database.ref("test", "location").set<dynamic> {
    // Set the variables
}.then { 
    // Succesfull promise
}.catch { 
    // Error promise
}
```

## Update a document
To update a document create a reference to the object and call the function `.update<dynamic>{}` on it.
set the type of the kotlin version of the object or leave it as dynamic to have uncontrolled input

```kotlin
import firebase.Firebase.Database.Companion.ref
import firebase.Firebase.Database.Companion.update

database.ref("test", "location").update<dynamic> {
    // Set the update variables
}.then { 
    // Succesfull promise
}.catch { 
    // Error promise
}
```

## Remove a document
To remove a document create a reference to the object and call the `.remove()` function on it.

```kotlin
import firebase.Firebase.Database.Companion.ref
import firebase.Firebase.Database.Companion.remove

database.ref("test", "location").remove().then { 
    // Succesfull promise
}.catch { 
    // Error promise
}
```

## Set a snapshot listener on a document
To set a snapshot listener on a document create a reference and call the `.onValue()` function on it.
The function expects a function block that will be triggered everytime a value of the object changes in the database

```kotlin
import firebase.Firebase.Database.Companion.ref
import firebase.Firebase.Database.Companion.onValue

val valueListener = database.ref("test", "location").onValue { 
    // this = the snapshot object 
    // Succesfull promise
}.catch { 
    // Error promise
}

// To unsubscribe the listener just call it
valueListener()
```

