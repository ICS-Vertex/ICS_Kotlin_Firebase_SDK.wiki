# Collections

## Get collection reference
To get a collection reference call the `.collection("name")` on the firestore implementation or on a document reference.
```kotlin
import firebase.Firebase.Store.Companion.collection

fireStore.collection("collectionName") // This will return a collection reference
```

## Get all documents from a collection
To get all document from a collection call the `.getDocs()` on the collection reference.

This will return a promise containing a firestoreDocSnapshot.

To itteriate over the documents call the `.docs{ }` on the snapshot object.
```kotlin
import firebase.Firebase.Store.Companion.collection
import firebase.Firebase.Store.Companion.getDocs
import firebase.wrappers.firestore.classes.doc.docs

fireStore.collection("test").getDocs().then{ snapshot ->
    snapshot.docs {
        // Do something with the document
    }
}
```

## Query documents from a collection
To query on documents from a collection call the `.query()` on the collection reference.
This functions expects query options.

Then call the `.getDocs()` function to get the firestoreDocSnapshot

To itteriate over the documents call the `.docs{ }` on the snapshot object.
```kotlin
import firebase.Firebase.Store.Companion.collection
import firebase.Firebase.Store.Companion.getDocs
import firebase.wrappers.firestore.classes.doc.docs
import firebase.Firebase.Store.Companion.limit
import firebase.Firebase.Store.Companion.query
import firebase.Firebase.Store.Companion.where

fireStore.collection("test")
    .query(where("name", WhereOperator.equal, "test"), limit(2))
    .getDocs()
    .then{ snapshot ->
        snapshot.docs {
            // Do something with the document
        }
    }
```

## Add snapshot listener on collection
You can add a snapshot listener with the `.onSnapshot { }` function on a collection reference.

The lambda function will trigger every time there is a change in the values of the reference

```kotlin
import firebase.Firebase.Store.Companion.collection
import firebase.Firebase.Store.Companion.onSnapshot
import firebase.wrappers.firestore.classes.doc.docs

//Create snapshot listener
val collectionSnapshot = fireStore.collection("test").onSnapshot {
    docs {
        // Do something with the document
    }
}

//Unsubscribe snapshot listener by calling it
collectionSnapshot()
```

# Documents

## Get document reference
To get a document reference call the `.doc("name")` function

```kotlin
import firebase.Firebase.Store.Companion.doc

fireStore.collection("test").doc("testingDocument") //This returns a document reference
```

## Get document
To get a single document you call the `.doc("name")` on the collection reference to get a document reference.

on the document reference you can call the `.getDoc()` function that return a promise with the firestore document

```kotlin
import firebase.Firebase.Store.Companion.collection
import firebase.Firebase.Store.Companion.doc
import firebase.Firebase.Store.Companion.getDoc

fireStore.collection("test").doc("testingDocument").getDoc().then { firestoreDoc ->
    // Do something with the document
}
```

## Add snapshot listener on document
You can add a snapshot listener with the `.onSnapshot { }` function on a document reference.

The lambda function will trigger every time there is a change in the values of the reference

```kotlin
import firebase.Firebase.Store.Companion.collection
import firebase.Firebase.Store.Companion.doc
import firebase.Firebase.Store.Companion.onSnapshot

//Create snapshot listener
val docSnapshot = fireStore.collection("test").doc("testingDocument").onSnapshot {
    // Do something with the document
}

//Unsubscribe snapshot listener by calling it
docSnapshot()
```