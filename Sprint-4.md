## Value Proposition
Our app makes it easier for restaurants and customers to connect. The Key features of Unibites App are:
Search Engine Priority: Restaurants pay a monthly fee to show up first in search results, drawing in more customers.
Exclusive Discounts: Restaurants can provide special deals through the app to encourage more visits.
User Recommendations: Students can write and read reviews, helping others decide where to eat.
Advanced Search Filters: Customers can quickly find places that match their dining needs.
Advertising Opportunities: We offer ad space to various businesses to reach a wider audience.
This approach makes our app essential for both restaurants looking to grow their customer base and customers seeking great places to eat around the University.

## Micro optimizations

### Flutter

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

### Kotlin
To start with very good news is that no memory leaks where detected by the profiling tool, so that indicated that the use of memory was optimal from the start:

![image](https://github.com/ISIS3510-202410-Team13/Wiki/assets/60239198/3b581c59-f54f-440f-8cef-0484901e89ac)

Second, when looking for other performance issues we noticed that the mapview was causing a huge use of CPU and other resources so we adjusted that view for better and smoother use of resources:

Before:

![image](https://github.com/ISIS3510-202410-Team13/Wiki/assets/60239198/3a8fd21f-8b4b-477a-883f-e009c427a4f1)
![image](https://github.com/ISIS3510-202410-Team13/Wiki/assets/60239198/9ddd9201-bb85-4046-a039-bc649c78fd5b)

After:
![image](https://github.com/ISIS3510-202410-Team13/Wiki/assets/60239198/c2ca4c07-9ace-4370-a87e-ced2763142b5)
![image](https://github.com/ISIS3510-202410-Team13/Wiki/assets/60239198/5d0827b9-474d-48fe-90d9-9adae7b031a6)

This changes allowed the application to reduce the use of CPU by 20% as shown on the images the use of CPU Dropped from 71% to 52% which is a great optimization considering the results and limits that the use of a demandant draw libraries.

On the HomeviewModel which is the class incharged of fetching the data and showing it to the user when it first Signs into the app, there was another CPU performance issue by the app using almost 20% of CPU without performing any other action than retrieving data from the external base so there where some optimizations and code refactoring here are the changes:

Before:
![image](https://github.com/ISIS3510-202410-Team13/Wiki/assets/60239198/653244cc-0fbc-4af7-819d-c3b739c1c994)
![image](https://github.com/ISIS3510-202410-Team13/Wiki/assets/60239198/5fdf890b-6f53-4224-905b-56b5b9f358d9)
![image](https://github.com/ISIS3510-202410-Team13/Wiki/assets/60239198/04833205-d1d7-4d3b-90b3-b08975e786a6)
![image](https://github.com/ISIS3510-202410-Team13/Wiki/assets/60239198/46bd5526-9304-43d0-8779-be81dc230a58)

After:
![image](https://github.com/ISIS3510-202410-Team13/Wiki/assets/60239198/3578dccb-46a8-4df8-829a-cecb45f8bb75)
![image](https://github.com/ISIS3510-202410-Team13/Wiki/assets/60239198/3e8c5e77-493e-4e83-9ba3-c5453e0bc66a)
![image](https://github.com/ISIS3510-202410-Team13/Wiki/assets/60239198/a1fc7368-607b-4041-8857-0c28b3054ff3)
![image](https://github.com/ISIS3510-202410-Team13/Wiki/assets/60239198/ea086d4b-fbbb-4b7d-a16e-5117b1557385)

The changes allowed a slight drop from the previous 15% to a 11% this is just a slight optimization but makes the app run smoother and have better response.

For the recent reviews feature that was added to the application that was using improperly the memmory and battery of the device so we optimized the verifications tasks for better memmory use and less battery consumption

Before:

![image](https://github.com/ISIS3510-202410-Team13/Wiki/assets/60239198/8e719ea0-977a-4716-8656-86de186e6caa)
![image](https://github.com/ISIS3510-202410-Team13/Wiki/assets/60239198/6ffeefb5-139e-41de-91c8-9c03f3757849)

After:
![image](https://github.com/ISIS3510-202410-Team13/Wiki/assets/60239198/fde80bf2-2958-4283-a299-9d59b1cb4784)
![image](https://github.com/ISIS3510-202410-Team13/Wiki/assets/60239198/40b35a65-dd4f-4bf3-9c09-69f56adfe664)

The proper use of memmory was slightly better and the current used by the device was lower meaning an improvement on the resources used

Also the new coupon feature was optimized the same problems that the review feature had

Before: 
![image](https://github.com/ISIS3510-202410-Team13/Wiki/assets/60239198/a2e5b311-d0d3-4764-935a-8819416e7ac5)
![image](https://github.com/ISIS3510-202410-Team13/Wiki/assets/60239198/463a8e33-56fb-4a7a-9c00-7b4f6b01c6fd)

After: 
![image](https://github.com/ISIS3510-202410-Team13/Wiki/assets/60239198/e98ab522-60e8-440f-89bb-4e45c39ba375)
![image](https://github.com/ISIS3510-202410-Team13/Wiki/assets/60239198/c95688f4-c59d-45f0-b8d7-e082fe0cac43)
![image](https://github.com/ISIS3510-202410-Team13/Wiki/assets/60239198/e91442a8-a694-41a2-8ba4-06cbfc8702ec)

There was still an improvement on the overall usage of memmory and battery.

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

### Type 2

* Are users effectively utilizing loyalty programs and promotions offered by participating establishments?

* Do users engage with the social features for example friend recommendations, photo sharing and how impactful are they on user activity?

### Type 3 Questions (New or Deprecated/Updated Features):

* Is there a need for a "hidden gems" section highlighting underrated establishments based on user ratings and engagement?

### Type 5 Questions (Combination of Types):
* Do users with higher app engagement (frequent searches, reviews, loyalty program usage) exhibit different patterns in terms of preferred cuisines, price ranges, or dietary restrictions compared to less engaged users? (combines type 2 and type 4)

## Eventual connectivity Scenarios

### Kotlin

### Cache use 
On the new reviews feature there was a caching strategy implemented also as we mentioned on the Sprint 3 the firestore libraries were the ones using the cache but now the cache memmory needs to be better handled to allow reviews to be stored and do not occupie more space than the strictly needed for the user to be seen.

![image](https://github.com/ISIS3510-202410-Team13/Wiki/assets/60239198/9311ec72-d416-4cdc-b86f-b61f672c729e)


### Local Storage
For the new implemented Coupon feature the local storage strategy was implemented by created a json file to store the latest coupons because these are not so common offers so this will be stored on a file that eventualy will be updated but this will not be a recurrent task so it is ok to be done this way.

![image](https://github.com/ISIS3510-202410-Team13/Wiki/assets/60239198/f8e222d9-7a9e-44e6-98f0-9df0aa720348)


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