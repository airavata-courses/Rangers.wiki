# Welcome to the Rangers wiki!

This project enables a user to rent and lease rooms. A user can Add listings and view listings depending on operations he does. He gets a notification via email on successful booking. A new user needs to register with a valid email address, password and OTP.

## Napkin Diagram
![Napkin diagram](https://github.com/airavata-courses/Rangers/blob/master/Napkin%20Drawing.png)
## Architecture Diagram
![Architecture diagram](https://github.com/airavata-courses/Rangers/blob/master/Architecture.png)

## Microservices:

User Service: This service is responsible for registering a new user, generating OTP, validating OTP, and login.
Technologies used: Java, MySQL

Room Service: This service is responsible for adding a new room and booking available rooms.
TEchnologies used: Node Js

Notification Service: responsible for sending notifications to user.
Technologies used: Python


## Project Workflow

1. Navigate to /login url.
2. For new User Click on register and enter details.
3. Click on Register, the user will be navigated to the home screen
4. On Home screen, there are two options available either to Add Listing or View Listings
5. On Clicking Add Listings, user will add the details and click Add button
6. Now if the same user has to view the listings, he has to logout and then re-login to select the view listings options. (We have deliberately done this)
7. On clicking the view listings, user will be able to see the listings and then Book a listing



## Contacts
Contact any of us if you need any help.  
Ameya Angal      - aangal@iu.edu  
Chaitrali Brahme - cbrahme@iu.edu  
Rohan Kasture    - rkasture@iu.edu  
