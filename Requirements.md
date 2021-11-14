The requirements are categorized into following topics:
* System Requirements
* Registration and Authentication
* Users and Authorization
* Services
* Balance
* Events
* Feed



## System Requirements
1. The system can be a web application or a mobile application
1. The backend can be written in Java or Python
1. There has to be a web api and a front-end project
1. The front-end project can be written in any framework
1. The system must have a registration system


## Registration and Authentication
1. The users can sign-up to the system
1. To sign-up the user must enter their name and password
1. Users can upload a profile picture
1. After signing-up the users can enter a short bio what they're good at and what they would like to learn when they sign up
1. The system shall ask the users to pick 3 categories from a list

## Users and Authorization
1. The system has three types of users: guests, users and admins
1. These three types of users have different privileges
1. Guests can view services and events
1. Users can view, offer and attend events and services
1. Users can follow other users
1. Users can flag services
1. Users can gain or spend their credits
1. Users initially have 5 credits in their account
1. Users' geolocation will be retrieved after being created and added to their profile
1. Users should have the option to delete their profile
1. The users can block other users from following them
1. Users can message other users
1. Users should be able to display all their messages
1. Users have a profile page displaying their information
1. Admins can review complaints
1. Admins can remove offerings and users
1. Admins have access to all user information


## Services
1. Services must be connected to a single user
1. Services can be offered by users only
1. User can attend services
1. Services must have a quota for attendees
1. Services must have a time information
1. Services must have a description
1. Services can be flagged by users to be reviewed
1. A service that has flags above a limit must be reviewed by an admin
1. Services can be searched by the users
1. Services that are not found in the system can be requested by users
1. Services must have an approval system
1. The approval of a service is done by the user who created that service
1. Services must display a location information

## Balance
1. A balance is directly tied to a user
1. Users initially have 5 credits in their balance
1. Consuming a service decreases the users' balance depending on the time of the service that was consumed
1. Providing a service increases the users' balance depending on the time of the service that was offered
1. There is an upper limit of the user balance
1. There is a lower limit of the user balance
1. The users cannot offer any services when they reach the upper limit of their balance
1. The users cannot consume any services when they reach the lower limit of their balance
1. Admins can reset the balance of users

## Events
1. The events are created by users
1. The users can participate in events
1. The system shall display the event information
1. The system shall display the guests of an event
1. The events shall have a comment section
1. The users can comment on the comment section of an event
1. The system should make recommendations to the users based on the past events that they have participated
1. Events must display the location of an event
1. Events do not have any approval system


## Homepage and Feed
1. Homepage should contain a link to user page and a feed
1. If the user is signed-in the feed displays the events and services created by the users that they follow
1. If a guest enters the system they see a list of services and events ordered from newest to oldest
