![Screenshot 2022-05-10 194518](https://user-images.githubusercontent.com/89368363/167752303-a6b4369a-8edc-4d66-903f-a6a29fd75a9c.png)
![Screenshot 2022-05-10 194536](https://user-images.githubusercontent.com/89368363/167752311-a8628532-4391-413b-a141-dc358a795bdf.png)
![Screenshot 2022-05-10 194555](https://user-images.githubusercontent.com/89368363/167752315-d0b7c89a-523f-47df-b0e4-5b979cdcaffe.png)

### Empathy map
![Screenshot 2022-05-10 202138](https://user-images.githubusercontent.com/89368363/167756061-41b8b42a-4904-436a-86c1-b2ea92d2e34d.png)

# User Authentication
## Demo
#### As a demo user:
> * I want to login in with two clicks. One to open the log in or sign up form and one to click a demo button.
> * I want to demo the nonprofit manager, volunteer and business manager experiences.
> * I expect to find demo user buttons in both the log in and sign up forms.
> * I expect to have access to all features of the website.
> * I do not expect to be able to change user settings.

## Visiting user
#### As an unregistered user:
> * I want to be able to search and filter items and requests.
> * I want to search for businesses and nonprofits.
> * I want to see individual organization pages.

## Sign Up
#### As a potential new user:
> * I want to be able to find the sign up form quickly in the navbar.
#### When I click on the sign up button:
> * I expect to signup via a popup or modal form.
> * I expect to select my organization and enter my role in the nonprofit or business.
> * I do not want to see all inputs at once. I expect to see a 'next' navigation button.
> * I expect to see a 'X' button to clear entries and an eye icon to see passwords I enter.
> * I expect to be redirected to the home page after successfully signing up.
#### When I enter bad data on the sign up form:
> * I would like the website to display descriptive errors and keep all input.
> * I want to know why my input failed and I do not want to enter in information again.

## Log In
As a logged out user:
> * I want to find the log in button quickly in the navbar.
#### When I click the log in button:
> * I expect the same layout of having a popup or modal form.
> * I would like to enter my email or phone number and password on a clearly laid out form.
> * After logging in, I just want the modal to close so that I do not get redirected elsewhere.
#### When I enter invalid data on the log-in form:
> * I would like the website to display descriptive errors and keep all input.
> * I want to know exactly why my input failed and I do not want to enter in information again.

## Log Out
#### As a logged in user:
> * I expect to find the log out button within the navbar.
> * If I cannot find the log out button fast, I will get frustrated.
#### While on any page of the site:
> * I expect to find the log out button in the navbar.



# Items
## Create a new food item
#### As a logged in business manager:
> * I expect to find a post button either in the navbar or somewhere near the top of the page.
> * I expect to see a popup or modal form, since the log in and sign up forms were modals.
#### When I'm creating a new item:
> * I want to create a new item post by uploading an image of leftover food.
> * I expect to enter an expiration date and quantity.
> * I want to preview my item before submitting it.
#### When I submit:
> * I expect to be redirected to the news feed with my post at the very top. 

# Requests
## Create a new request
#### As a logged in nonprofit manager:
> * I expect to find a post button either in the navbar or somewhere near the top of the page.
> * I expect to see a popup or modal form, since the log in and sign up forms were modals.
#### When I'm creating a new request:
> * I want to create a new request post by Entering a short title, a description about what I'm looking for and the quantity I would like.
> * I expect to enter an end date for the post in case it is a temporary need.
> * I want to preview my request before submitting it.
#### When I submit:
> * I expect to be redirected to the news feed with my request at the very top. 


## Read Restaurant Listings
#### Regardless of being logged in:
> * I expect to be able to view all restaurant listings available
> * I expect to be able to see reviews for each of those restaurants
#### When I'm on the restaurant listings page:
> * I expect to view all restaurants with key details and a rating in a succinct container.
> * I expect to be able to search for a restaurant according to the suggested search variables. (i.e. cuisine or name)
#### When I search for a restaurant:
> * I expect to see a list of restaurants that match what I searched
#### When I am logged in and am a business owner:
> * When I'm on my profile page I can see an option to view my owned restaurants


## Update a Restaurant Listing
#### When I am logged in as the owner of a restaurant:
> * I want to edit any restaurant listings I own by clicking an edit button.
> * I expect to be taken to a form page identical to creating a new restaurant listing pre-populated with the previous values.

## Delete a Restaurant Listing
#### When I am logged in as the owner of a restaurant:
> * I want to be able to delete my restaurant listings

# Reservations - [Return to Top](https://github.com/willkee/FindTable/wiki/User-Stories#)
## Create Reservation
#### As a logged in user:
> * I want to be able to create a reservation for a specific restaurant
> * When I click on an available time slot I expect the reservation form modal to appear
> * When the create reservation modal is displayed I expect to be able to be able to fill out the necessary form data and click submit to create the reservation

## Read Reservations
#### As a logged in or logged out user:
> * I want to be able to view open reservation time slots for a specific restaurant
> * When I am on the home page or discover/explore page I expect to see the nearest 3 available time slots for a specific restaurant
> * When I am on a specific restaurant's page I expect to see all available time slots for a specific restaurant

## Update Reservation
#### As a logged in user:
> * I want to be able to update a reservation for a specific restaurant
> * When I'm on my profile page I expect my current reservations to be displayed if I click on the reservations tab
> * I can see a calendar link in the navigation bar to easily modify an existing reservation
> * When a current reservation is displayed I expect to be able to click 'modify' to display the reservation edit modal and upon submitting, the reservation will be updated

## Delete Reservation
#### As a logged in user:
> * I want to be able to delete a reservation for a specific restaurant
> * I can see a calendar link in the navigation bar to easily delete an existing reservation
> * When I'm on my profile page I expect my current reservations to be displayed if I click on the 'reservations' tab
> * When a current reservation is displayed I expect to be able to click 'delete' to display the reservation edit modal and upon submitting, the reservation will be deleted


# Ratings & Reviews - [Return to Top](https://github.com/willkee/FindTable/wiki/User-Stories#)
## Create a rating and review
#### As a logged in user:
> * I want to be able to leave a rating with a review of a restaurant that I have had a reservation at

#### As an unregistered user:
> * I expect to be prompted to sign in if I would like to leave a review for a restaurant

## Read Ratings and Reviews
#### As a logged in user:
> * I want to be able to see my previous reviews and which restaurant they belong to
> * I expect to see all the other reviews for the restaurant I am also leaving a review on

#### As an unregistered user:
> * I want to be able to see all the reviews of a restaurant

## Update Ratings and Reviews
#### As a logged in user:
> * I expect there to be an edit button attached to any review that belongs to me
> * I expect to be taken to a form that pre-populates previous review I left, but does not allow me to edit it, but add an update if I have revisited the restaurant.
> * I want to be able to change my rating of the restaurant.

## Delete Ratings and Reviews
#### As a logged in user:
> * I expect there to be a delete button to remove the review I have left.
> * I expect my previous review to be removed and replaced with a 'redacted' review box.


# Favorites - [Return to Top](https://github.com/willkee/FindTable/wiki/User-Stories#)
## Adding to Favorites
#### As a logged in user:
> * I expect to see a 'heart' icon on a restaurant's page which indicates the ability to be added to a 'favorites' list.
#### As an unregistered user:
> * I expect to be directed to the sign in page if I try to add a favorite.

## Viewing Favorites
#### As a logged in user:
> * I expect to see a list of my favorite restaurants that I have chosen to add

## Deleting Favorites
#### As a logged in user:
> * I want to be able to delete a favorited restaurant from either the restaurant's page itself by clicking the 'heart' again or clicking the delete button in the favorites list.
