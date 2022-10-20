# Create user

## Create user with email and password
```kotlin
import firebase.Firebase.Auth.Companion.createUser

authentication.createUser("test@test.nl", "password").then { userObject ->
    //Do something with the user
}
```

# Sign in & out

## Sign in wit email and password
```kotlin
import firebase.Firebase.Auth.Companion.signIn

authentication.signIn( "test@test.nl" , "password").then { userObject ->
    //Do something with the user
}.catch {
    // Error promise
}
```

## Sign in with Auth provider (Popup)
```kotlin
import firebase.Firebase.Auth.Companion.signInWithPopup
import firebase.wrappers.authentication.GoogleAuthProvider

authentication.signInWithPopup(GoogleAuthProvider()).then { userObject ->
    //Do something with the user
}.catch {
    // Error promise
}
```

## Sign out user
```kotlin
authentication.signOut().then {
    // Successfull promise
}.catch {
    // Error promise
}
```

# Track authentication state
The onAuthStateChanged function will trigger every time the authentication is changed
```kotlin
import firebase.Firebase.Auth.Companion.onAuthStateChanged

authentication.onAuthStateChanged { userObject ->
    //Do something with the user
}
```

The beforeAuthSateChanged function will trigger every time before the auth stat will change
```kotlin
import firebase.Firebase.Auth.Companion.beforeAuthStateChanged

authentication.beforeAuthStateChanged { userObject ->
    //Do something with the user
}
```

# Update functions for user
user is the value from the user field from the sign in responses

## Update user profile
```kotlin
import firebase.Firebase.Auth.Companion.updateProfile

user.updateProfile { 
    displayName = ""
    photoUrl = ""
}.then {
    // Successfull promise
}.catch {
    // Error promise
}
```

## Update user email
```kotlin
user.updateEmail("test@test.nl").then {
    // Successfull promise
}.catch {
    // Error promise
}
```

## Update user password
```kotlin
user.updatePassword("newPassword").then {
    // Successfull promise
}.catch {
    // Error promise
}
```
