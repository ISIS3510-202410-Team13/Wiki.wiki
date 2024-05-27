## Value Proposition

## Micro optimizations

For starters, we noticed we were getting an error in the code execution, this error suggested a memory leak somewhere in the code for the map view

![imagen](https://github.com/ISIS3510-202410-Team13/Wiki/assets/58237454/150e04ff-044b-4c1c-b9dd-d2b92038d497)
![imagen](https://github.com/ISIS3510-202410-Team13/Wiki/assets/58237454/1d00cfed-f562-499d-8abc-418ba10e27bf)

That was first and foremost the main thing that needed to be fixed, the way in which we fixed this was by implementing a StreamSubcription, this allowed us to only update the state of the widget when the location of the user changed, we also added several checks to make sure the widget was actually loaded in the widget tree before changing the state:

![imagen](https://github.com/ISIS3510-202410-Team13/Wiki/assets/58237454/99540c72-1838-4e70-a12c-b311365c159e)

Finally, we made it so that the subscription would be cancelled after the widget is disposed, to make sure the state wouldn't be updated after the widget is disposed:

![imagen](https://github.com/ISIS3510-202410-Team13/Wiki/assets/58237454/e82c7143-c9ee-461a-8201-836fa5a42d71)

We ran CPU profilers both before and after fixing this memory leak, and we found significant differences in the application after closing the mapview widget:

Before, we can see several processes that took up to 3 and a half seconds to be completed, and a grand total of 3 that took over a full second to complete:
![imagen](https://github.com/ISIS3510-202410-Team13/Wiki/assets/58237454/d10f6027-252a-4327-83b2-8d0c9a3c716a)

After the fix, we can notice that the longest task now only took 1.8 seconds to be completed, and this is the only task that took over a second to be completed, therefore, we can assume this micro-optimization had a significant impact in the app's performance.
![imagen](https://github.com/ISIS3510-202410-Team13/Wiki/assets/58237454/90579cc8-6e03-4f79-8a11-b8f7635e6a33)



## Implemented Features
* Application Login (Sprint 2)
* Map View (Sprint 2)
* Search and filter Tab (Sprint 2)
* Home page (Sprint 2)
* Restaurant details view (Sprint 2)
* Map View for restaurant.(Sprint 3)
* Cache for data to be shown. (Sprint 3)
* Preferences form, view and detail. (Sprint 3)
* Multi-thread fetch for Firestore data retrieve. (Sprint 3)
* Sign up / sign in states, detail and view. (Sprint 3)
* Map Routes from user current location to restaurant location. (Sprint 3)
* Fingerprint authentication. (Sprint 3)
* Registration Cache strategy for eventual connection. (Sprint 3)
* Review View and backed logic (Sprint 4)
* Coupon View and backed logic (Sprint 4)
* Cache Usage Strategy for Coupon management (Sprint 4)
* Local Storage Strategy for the reviews of the users (Sprint 4)
* Eventual Conectivity applied for both views (Sprint 4)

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

### Reviews with localstorage

When the reviews are retrieved from the backend of the application, they are saved to a file that's stored on the device, and if network conectivity fails, instead of loading the reviews from the database, the app falls back to loading those that are saved in the device instead. Also, since the restaurant's images can't be loaded without internet connection, if the connection is down, a generic image is shown in its place.

### Coupon Using a Caching fall back to network strategy
When the coupons are retrieved from the backend of the application the most important information of the coupon (Description, ID, End Date) are saved in Shared Preferences Cache, and even if network conectivity fails, the application load the coupon information and checks the coupon end date to ensure that if the coupon is expired, it is disabled from the user and the user cannot use it or see the qr code.

## Cache Strategies

* Usage the firestore library cache to use the items previously stored.
* Saving the users coupon information in cache and check coupon validity by date even if there is no connection.



## LocalStorage Strategies

* Usage of local storage to store users and restaurants review information.


## Eventual Conectivity

* Using cache and firestore conection statuses, in case a user wants to use a coupon, he can get the coupon code even if he does not have an internet connection. The validity of the coupon is also checked by date even if there is no internet.

* Using Localstorage and saved generic images, in case a user wants to see the reviews for a restaurant, they will be able to see previously saved reviews and the restaurant's pictures will be replaced with a generic image instead of an error.

## Ethics video

The respective Ethics video link can be found [here](https://www.youtube.com/watch?v=o-ReptcjnzA)

## Repository handling practices

The following video is our research on good practices for GitHub repositories [click here](https://www.youtube.com/watch?v=bhiinhnBYfM)