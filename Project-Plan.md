## Purpose & Audience
This document serves as a reference guide for our development strategy. It is intended for use by team members and by those who are interested in the timeline of the project. Other development teams may use this document to understand similar issues and roadblocks, and how our team mitigated them. 

## Risks & Mitigation Strategies

### Weeks 1-5
We have identified client server communication as a risk, as well as checking ride request requirements for accuracy (specifically location bounds). Major design components include the front end user interface, which will be done in HTML and CSS, scripts written in JQuery will be used to communicate with the server (back-end), and eventually send requests to a MongoDB database. We will use a Rider object, which includes relevant user fields to represent users. 
From a security standpoint, we run the risk of not creating a protected login page for dispatchers. User data needs to be secured, and doing so may involve the eventual purchase of a certificate and/or coordination with the University. 
From a development standpoint, we have identified potential risk in communication between an android app and the existing web app. The mobile application needs to be compatible with the same backend database as the web application, and both must submit ride requests in real time, as well as check user input in real time. 

### Weeks 5-7
We have identified a risk in providing multiple use case scenarios in the mobile application. Our application works for use case scenario 1, allowing the rider to submit a ride, however, use case scenario 2, allowing a dispatcher to handle the request, will not function in the same application. Possible mitigation strategies include requiring a user to login to the application and displaying different scenarios based on user login, although due to minimal experience in app development with Android Studio, this may be unfeasible. We also considered creating two mobile applications for each use case scenario, however, getting them to communicate with one another and with the shared database may not be doable in the allotted time. Another strategy we considered was creating a mobile application only intended for use case scenario 1, in which a user requests a ride. This will likely be our plan of action. 


### Weeks 7-9
We have identified a risk in getting our mobile application to communicate with the same database as our web application. Ride requests do not submit to the database. Due to time constraints, we have decided to build the mobile application as ready to be connected to a database hosted on a different server. This is the most practical solution because the server that currently hosts our database and web app is not a long term option, and will need to be changed before go live. 
We have also identified a risk in the map API implementation, as FireBase does not accurately store and save our users location data. To mitigate this risk in limited time, we will use the map as a visual tool and still require users to manually enter their address. 


## Assignment of Responsibilities

Team Member | Role
------------ | -------------
Katie Lilliard | Map Implementation, Web Application Front End
Matthew Cone | Web Application Back End
Zoe Olson | Android Application Design & Development
Lindy Myers | Android Application Design & Development, Web Application Front End

## Milestones

Part | Milestone | Reached
------------ | ------------- | ------------- 
Web Application Finished | Go Live! | 4/25/16
Map Implementation | Maps Displays Web Application | 5/16/2016
Map Implementation | 'Drop Pin' Feature Functional | 5/20/2016
Android Application | First Screen Complete | 5/17/2016
Android Application | Second Screens Complete with Button Handling | 5/23/2016


## Iterations
### Project1:
Week 1: Educating ourselves
Week 2: Lindy and Katie work on front end, Matti works on back end
Week 3: Lindy designs, Matti and Katie connect front and back end
Week 4: Testing and frills

### Project2:
- Mobile GPS tracking
- Mobile app for user input
- Separate website for dispatchers
