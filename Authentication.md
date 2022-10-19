# Create user

## Create user with email and password
```kotlin
import firebase.Firebase.Auth.Companion.createUser

authentication.createUser("test@test.nl", "password").then { userObject ->
    //Do somethign with the user
}
```

# Sign in

## Sign in wit email and password
```kotlin
import firebase.Firebase.Auth.Companion.signIn

authentication.signIn( "test@test.nl" , "password").then { userObject ->
    //Do somethign with the user
}
```

## Sign in with Auth provider (Popup)
```kotlin
import firebase.Firebase.Auth.Companion.signInWithPopup
import firebase.wrappers.authentication.GoogleAuthProvider

authentication.signInWithPopup(GoogleAuthProvider()).then { userObject ->
    //Do somethign with the user
}
```

# Track authentication state
The onAuthStateChanged function will be trigger every time the authentication is changed
```kotlin
import firebase.Firebase.Auth.Companion.onAuthStateChanged

authentication.onAuthStateChanged { userObject ->
    //Do somethign with the user
}
```

The beforeAuthSateChanged function will be trigger every time before the auth stat will change
```kotlin
import firebase.Firebase.Auth.Companion.beforeAuthStateChanged

authentication.beforeAuthStateChanged { userObject ->
    //Do somethign with the user
}
```

# Update functions for user

## Update user profile
userObject is the value from the user field from the sign in responses
```kotlin
import firebase.Firebase.Auth.Companion.updateProfile

userObject.user.updateProfile { 
    displayName = ""
    photoUrl = ""
}
```
