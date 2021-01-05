# Project User Guide

***

## About my project:
I created a car service application that allows the user to enter a booking to get there car serviced and then view the bookings that 
are booked in also. I thought it was a nice example to show my skills I have learned working with react during this module.

I created 4 pages for this project, 6 components and have added a CSS file in the components folder. I also have the backend folder with the server file.

I have several features in my project that I have added to go beyond the projects requirements that I will discuss also.

## Page 1: Home page
This is the landing page for the Localhost:3000, I have a bootstrap navbar containing the links between each page on the app. I have added a bootstrap carousel to the app as I feel it catches a users attention and felt it would be a nice extra feature for the project. I have also added images and extra text explaining the use of the app and its purpose.

## Page 2: Bookings Page
This is to display the current bookings for the car service. It shows the booking name,car type, reg, date and picture of the car. You can edit these bookings and delete them also. The data shown on this page is stored in my MongoDB collection and is read from there. I used the bootstrap card component to display the details. I also made changes to the page in the CSS file to make it

## Page 3: Edit page
you can only access this page by clicking on the change details link on the bookings page, it allows you to change the details of a booking. When you submit the changes you can click the bookings page again and the changes will be applied. Also made changes to styling with CSS.

## Page 4: Contact page
This is where you enter your booking into the 5 fields like I mentioned above. When you enter your details and submit them, an alert will appear and you must hit ok for the data to be submitted.Your details will show on the bookings page and will be stored in the MongoDb collection.