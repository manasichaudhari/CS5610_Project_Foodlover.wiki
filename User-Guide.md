Project URL: https://manasi-website.herokuapp.com/project/#!/

Project description
FoodLover web app lets a user search for places in a particular location. Based on initial search results, a user can select a place and take a look at further details like timings, contact details, top reviews etc. A user after logging in can like and review places. A user can also place an order if API provides menu and price information. My app is tested and works well on Android ans iOS phones, iPad, small and large screens including macOSX & windows desktop

Users
There are 4 types of users in the system:
1. Anonymous: 
* Can use the FoodLover web-app without having to register or login
* An anonymous user can review a place anonymously

2. User: 
* A logged in user can search and look up details about a place
* Can review places, like places, follow other users based on their reviews 
* Order food online if API provides menu and price information. Online ordering is only available for restaurants whose menu as well as cost is available. For some restaurants Foursquare only has the menu but not the price, in that case online ordering option is not available
* A user can Register, see their Profile summary, Update profile and Delete profile(CRUD)

3. Manager:
* A restaurant manager has all the features as a user, but apart from that a manager can view all orders
* A manager can also delete an order if it is not possible for him to process it
* A manager cannot create himself, it has to happen through the admin, because an admin would have to authenticate the identity of a manager so that someone doesn’t fake their identity. 

4. Admin:
* In addition to all the functionalities of a normal user, an admin can view all users and their role
* An admin can view user acitivities like their favorite places, reviews. An admin has the option of deleting a review if it is inappropriate or showcases some false content. An admin can also view and delete user orders
* An admin can assign different roles like manager or admin.
* Delete a user or manager if some scam is reported 
* An admin cannot delete himself nor can he delete other admin users if there are more than 1 admin users. 

User guide (Demo video link https://www.youtube.com/watch?v=NunqKkBqbjA&feature=youtu.be)

Normal user-
* In the home page, search is default to Place: ‘Best places’ & Location: ‘Seattle’. But a user can enter search text in textbox and location in city and look up desired places. The city textbox provides Autocomplete feature for city 
* The search result page contains a brief summary of places including address, place type, rating out of 10, contact number and an option to look up that place on Google Maps. The search result page also displays a picture of the place
* Based on search results, a user can click a place of his interest and that will take him to details page of a particular place. 
* The details page has detailed information about a place like address, total check-ins, Contact number, Open Timings, link to visit website, an option to order online if menu is available, an image of a place
* Details page also displays top 6 reviews from Foursquare and an option for a user to post their own review. Users can like places and follow other users based on their reviews. A user can only follow other user on comments section of details page, because user search is not the purpose of my website
* A user can delete their own reviews or like and unlike a place. If online ordering option is available, clicking that will land the user in restaurant details page
* Restaurant menu details page will list the menu from which the user has to select at least one item to be able to place an order. 
* After submitting the order a user will be directed to the bill view page showing summary of the ordered items and bill amount.
* At any point during navigating the website, the user has the option of going to Project home page by clicking FoodLover logo on top left. Also from anywhere a user can go to his own profile or log out of the website. This can be done by clicking on the username displayed on the top of the page and delecting appropriate option
* Profile page displays a summary of  your profile and activities. A user can edit profile details from here or delete profile by selecting appropriate icon. 
* Profile page also contains a list of your favorite places, your reviews for places, people whom you follow, people who follow you and your orders. From profile page, you can delete your favorite places, reviews, people whom you follow. But a user cannot delete his orders and people who follow a user.

Manager User:
* A restaurant manager has all the functionalities of a normal user mentioned above
* Apart from that on his profile page, apart from update and delete he has a button to view orders that will direct him to a page showing all order details, like order placed by, from restaurant and order ID.
* A manager can delete an order

Admin User:
* An admin has all the functionalities of a normal user except that he can’t delete himself
* An admin cannot delete any other admin user, if there is more than one admin user
* In admin profile page, he has a View Dashboard button that takes him to a page showing all users and their activities. There are 4 tabs: 
* Users tab: Shows a list of all users, their role and an option to delete a user or assign different roles like Manager or Admin.
* Marked Favorite tab: Shows user’s name and placed they marked as favorite
* User Reviews tab: Displays reviews posted by users along with details on what restaurant the review was posted for. An admin has an option of deleting a review if it seems to be inappropriate
* Orders Placed tab: Displays all orders from users and an option to delete an order.

Future work:
* Allow reservations for restaurants that are listed on opentable, i.e. use opentable API and integrate it in my web-app to allow restaurant reservations
* In addition to restaurant reservations, hotel bookings feature can also be added by integrating with        TripAdvisor or similar APIs
