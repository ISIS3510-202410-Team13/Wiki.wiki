## Implemented Features

## Bussiness questions

## Eventual connectivity strategies

### Kotlin

#### Sign in / sign up state
The state where an user is logged in on a device is stored on the local storeage of the application allowing the app to "remember" if an user is logged in and can bypass the sign up / sign in screen, it also remembers the users preferences by storaging them in the device's local storage.

### Cache use 
As we use the Firestore by default the library uses cache by allowing the programmer configure the settings for cache use and the items fetched to store, here is an example from the kotlin project: 

![image](https://github.com/ISIS3510-202410-Team13/Wiki/assets/60239198/f75c8391-c8ae-422f-b9d3-168072dc0268)


### Flutter 

## Implemented strategies

### Kotlin

#### Multi-threading 
As mentioned before the Firestore fetch is done by using a multi-threading strategy which in kotlin is known as co-routine with the parameter Dispatchers.IO which is the optimized threads for network and disk tasks here is an example from our code:

![image](https://github.com/ISIS3510-202410-Team13/Wiki/assets/60239198/ae56f62f-51d8-409b-9a6e-b8540eeff919)

### Flutter

## Ethics video