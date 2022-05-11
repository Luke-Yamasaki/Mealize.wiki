![Screenshot 2022-05-10 194518](https://user-images.githubusercontent.com/89368363/167752303-a6b4369a-8edc-4d66-903f-a6a29fd75a9c.png)
![Screenshot 2022-05-10 194536](https://user-images.githubusercontent.com/89368363/167752311-a8628532-4391-413b-a141-dc358a795bdf.png)
![Screenshot 2022-05-10 194555](https://user-images.githubusercontent.com/89368363/167752315-d0b7c89a-523f-47df-b0e4-5b979cdcaffe.png)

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


## Read items and requests
#### Regardless of being logged in:
> * I expect to be able to view all items and requests
> * I expect to be able to see available, pending, completed and expired items and requests.
> * I expect Mealize to archive all posts so that I have a good understanding of food waste in my city.
#### When I'm on the home page:
> * I expect to view all posts and filter them by favorites, availability, type and organization.
#### When I search for a restaurant:
> * I expect to be able to search for food categories, businesses and nonprofits in the search bar.
#### When I am logged in and am a manager:
> * When I'm on my profile settings page I expect to see all of my posts.

## Update an item or request
#### When I am logged in as a manager:
> * I want to edit my posts by clicking an edit button that replaces the usual request or ask question button.
> * I expect to see the same modal form but have it be pre-populated with the previous values.
> * When I click on the input, I expect the data to persist and not disappear so that I don't have to re-enter information.

## Delete an item or request
#### When I am logged in as a manager:
> * I want to be able to delete my post by clicking on a delete button that replaces the usual request or ask question buttons.

# Reserve pickup time
## Create Reservation
#### As a logged in nonprofit manager:
> * I want to be able to create a reservation to pick up food from a business.
> * When I click on an available time slot I expect the reservation form modal to appear.
> * When the create reservation modal is displayed I expect to see a list of time slots as well as the business's address.

## Read Reservations
#### As a logged in nonprofit manager:
> * When I am on a specific business's page I want to view business hours and open reservation time slots
> * When I'm on my profile settings page I expect my current reservations to be displayed if I click on the reservations tab
> * I also expect to see requests in process in the notification bar directly under the navbar.

## Update Reservation
#### As a logged in nonprofit manager:
> * I want to be able to update a reservation for an item by clicking on the item in my feed, notification bar or profile settings page.
> * When a current reservation is displayed I expect to be able to click 'edit' to display the reservation edit modal.
> * If my new request time is valid, I want the item to update.

## Delete Reservation
#### As a logged in nonprofit manager:
> * I want to be able to delete a reservation
> * I expect to follow the same steps as editing, but press a button with a different color
> * I expect to see a warning message before I confirm the deletion


# Messages
## Sending a message
#### As a logged in nonprofit or business manager:
> * I want to be able to click on the ask a question button to send a message to a user
> * I want to be able to respond to messages with an easy to use interface.

#### As a volunteer:
> * I do not expect to be able to send messages to businesses
> * I expect to be able to communicate with my manager through messages
> * I expect to be able to send emergency messages to my manager

## Read Messages
#### As a logged in user:
> * I want to be able to see all of my messages by clicking the inbox icon
> * I want to be able to filter through messages by date
> * I expect to see a notification either in the notification bar or a red dot on the top right corner of the inbox icon

## Update Messages
#### As a logged in user:
> * I expect to be able to edit my messages by clicking on an edit button or underlined red text
> * I expect to see the old message get crossed out like on Slack or see an 'edited' text outside of the message container

## Delete Messages
#### As a logged in user:
> * I expect there to be a delete button or underlined red text next to my message
> * I expect my previous message container to have a grey fill with text saying 'deleted message' with a timestamp

# Favorites
## Adding to Favorites
#### As a logged in user:
> * I expect to see a low opacity heart icon on an item or request card.
> * If I click on it, I expect to see the icon get filled in and have the card added to my favorites list.
#### As an unregistered user:
> * I do not expect to see a heart icon at all.

## Viewing Favorites
#### As a logged in user:
> * I expect to see a favorites filter or page that contains all of my liked items or requests.

## Deleting Favorites
#### As a logged in user:
> * I want to be able to delete liked posts by clicking on the hear icon.
> * I expect the fill of the icon to go back to low opacity mode.
