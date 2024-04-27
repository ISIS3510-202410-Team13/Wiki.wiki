## Implemented Features

* Map View for restaurant.
* Cache for data to be shown.
* Preferences form, view and detail.
* Multi-thread fetch for Firestore data retrieve.
* Sign up / sign in states, detail and view.
* Map Routes from user current location to restaurant location.
* Fingerprint authentication.
* Registration Cache strategie for eventual connection.

## Bussiness questions

### Type 4 

* Can user data and app usage patterns be used to identify trending cuisines or hidden popularities among specific student groups?

* Can app data be anonymized and aggregated to provide valuable insights to participating restaurants about user preferences and optimize their offerings?


## Eventual connectivity Scenarios

### Kotlin

#### Sign in / sign up state
The state where an user is logged in on a device is stored on the local storeage of the application allowing the app to "remember" if an user is logged in and can bypass the sign up / sign in screen, it also remembers the users preferences by storaging them in the device's local storage.

### Cache use 
As we use the Firestore by default the library uses cache by allowing the programmer configure the settings for cache use and the items fetched to store, here is an example from the kotlin project: 

![image](https://github.com/ISIS3510-202410-Team13/Wiki/assets/60239198/f75c8391-c8ae-422f-b9d3-168072dc0268)

### Flutter

#### Register using Cache 
When the application starts, the user has the option to register in the application and then login. However, this user may have lost conection filling out the registration form, so when the user presses the registration button, if there is no internet connection, the fields entered by the user in the registration will be saved in a volatile cache. When the user tries to enter the application again and has an internet connection, the previously executed registration operation will be generated and the user will no longer have to fill out the registration form again.

### LogIn using Fingerprint & FaceId auth with localStorage

When the users logs in, they have the option that when they log in they can use touch id in their next login by pressing a checkbox. This login operation will save the user's encrypted credentials in local storage so that the next time, if they press the fingerprint login button, they will not have to fill out the login form again.



## Cache Strategies

* Usage the firestore library cache to use the items previously stored.
* Saving the user registration form in cache to use in case there is no internet connection.


## LocalStorage Strategies

* Usage of local storage to store the users login form credentials when they decide to use fingerprint instead of filling the login form with the credentials.
* Saving the user preferences (e.g. is she vegan?, distance prefered?, price range? etc.)
* Usage of local storage for the user preferences so that restaurants are shown based on those preferences, here is the implementation method for the local storage in Kotlin: 

![image](https://github.com/ISIS3510-202410-Team13/Wiki/assets/60239198/ec975ff7-33bd-4140-bde1-7857cd682d14)


## Multithreading strategies


* As mentioned before the Firestore fetch is done by using a multi-threading strategy which in kotlin is known as co-routine with the parameter Dispatchers.IO which is the optimized threads for network and disk tasks here is an example from our code:

![image](https://github.com/ISIS3510-202410-Team13/Wiki/assets/60239198/ae56f62f-51d8-409b-9a6e-b8540eeff919)

## Eventual Conectivity

* Using cache and firestore conection statuses, in case an user performs registration operation and there's no internet connection this operation is performed right when the user gets internet connection again.

* using local storage in case there is no internet connection when the user performs the preferences registry this allows the app to push the data to Firestore when the user has internet connection again.

## Ethics video

The respective Ethics video link can be found [here](https://www.youtube.com/watch?v=o-ReptcjnzA)

## Repository handling practices

The following video is our research on good practices for GitHub repositories [click here](https://www.youtube.com/watch?v=bhiinhnBYfM)