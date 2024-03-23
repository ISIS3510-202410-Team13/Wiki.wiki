## Bussiness Questions

### Type 1 Questions (App Telemetry): 

1. Which screens/features experience the highest crash rates and at what user interaction points do they occur? 

2. What is the average download and loading times for the app across different devices and network connections? 

 

### Type 2 Questions (Direct User Experience Improvement): 

1. How do users currently search for restaurants? Are filters being used effectively, and which filters are used most often? 

2. What percentage of users engage with reviews and ratings, and how do these user-generated content features impact their dining choices? 

3. Are users effectively utilizing loyalty programs and promotions offered by participating establishments? 

4. Do users engage with the social features for example friend recommendations, photo sharing and how impactful are they on user activity? 

 

### Type 3 Questions (New or Deprecated/Updated Features): 

Would implementing personalized recommendations based on user history and preferences be valuable, and if so, what algorithms/data points would be most effective? 

Should the app integrate live table reservation functionalities or partner with online ordering platforms? 

1. Is there a need for a "hidden gems" section highlighting underrated establishments based on user ratings and engagement? 

2. Could adding dietary restriction filters and allergen information improve user experience and attract wider user demographics? 

 

### Type 4 Questions (Benefits from Data) 

1. Can user data and app usage patterns be used to identify trending cuisines or hidden popularities among specific student groups? 

2. Can app data be anonymized and aggregated to provide valuable insights to participating restaurants about user preferences and optimize their offerings? 

 

### Type 5 Questions (Combination of Types): 

1. Do users with higher app engagement (frequent searches, reviews, loyalty program usage) exhibit different patterns in terms of preferred cuisines, price ranges, or dietary restrictions compared to less engaged users? (combines type 2 and type 4) 

2. Do app crashes or slow loading times correlate with specific features or user demographics, and how can these insights be used to improve app performance and user experience? (combines type 1 and type 2)

## Implemented Functionalities
* Application Login
* Map View
* Search and filter Tab
* Home page
* Restaurant details view


## Analytics pipeline

## Solution Architechture

## Architectural design rationale

![DiagramaBackend drawio(1)](https://github.com/ISIS3510-202410-Team13/Wiki/assets/58237454/aa463594-e2cc-4412-b9f6-42167bb645d6)
In this proposed diagram for the application's backend we can note the following:

First, the only connection between the data layer and the application layer is the DB access manager component, while this is not noted in the diagram itself, this component is a Singleton, meaning that only one instance of this component will be executed through the application.

Moving to the right, we can see DAOs for the most important parts of our application, those being Restaurant, Coupon, Review, Authentication and users.

Moving on, we can see Repositories that communicate with these DAOs, one for everything related to the restaurants, another one for everything related to the users, and finally, one for everything related to the reviews, given that these are complex enough for them to need their own repository to be managed.

Finally, in the service layer we have two services, one for the restaurants and one for the users, this time we only have two since reviews can be seen both from the side of the restaurants and the side of the users.