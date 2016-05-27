# Purpose of Proposed System

The purpose of the Safe Ride project is to create a web-based app and an accompanying android app that makes it easier for the users to make a reservation for a ride with Safe Ride at night.  The intended audience for this app is the students, faculty and staff of the University of Oregon and the employees of Safe Ride.

## Value
This app will make it not only easier for students, faculty or staff to request a ride with Safe Ride but will also make it easier for dispatchers to organize rides in the most efficient way possible.  This web-based app will become most useful during the busiest times for Safe Ride every night, 9-10pm Sunday-Thursday and 8-11pm Friday-Saturday.  It will make it so riders will be able to get a confirmation as to whether or not they can schedule a ride that fits into the schedule.  It will also make scheduling smoother for dispatchers in the office during these busy times.  


## Stakeholders
•	App Users
o	Riders: Efficiently request a ride over the phone or computer
o	Dispatch: Have request information clearly laid out for ease of scheduling rides


# System context
We are building our program with HTML, CSS and Java Script on our front-end and then Express, Mongoose and Mongodb on our back-end.  For this updated project we plan to add a map feature to it so we will be using Google Maps API.


# Use Cases
### Scenario 1: Rider requests a pick up:
**Input fields**
- Name
- UO ID number
- Phone number
- Party size
- Desired pick-up time
- Pick-up location
- Drop-off location
- Any additional information (like having a bike)

### Scenario 2: Dispatcher retrieves request information:
- Go to Saferide & submit login information
- Click button to retrieve list of requests
- The above information in list form of all rider requests

### Other requirements
- Only dispatchers will be only ones allowed to see who has requested a ride and where they are going
- Allow an ‘undue’ / ‘edit’ / ‘delete’ capabilities for both the riders and dispatchers
- Adding Google mapping to the web-based app to make it easier for riders to say where to be picked-up/dropped-off.





