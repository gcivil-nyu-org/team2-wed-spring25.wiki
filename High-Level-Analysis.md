# High-Level Context Diagram
![Blank diagram (1)](https://github.com/user-attachments/assets/54ad43d2-df55-4da1-8d66-df2173a07e85)


# User Personas

## User

In our application, users are individuals who are concerned with getting safely to their destination and want to find a route that appeases their concerns. Users can register on the platform and enter a starting location and a destination. Users can then view a list of the routes available to them and filter through the routes by frequency of historical crime, cleanliness, and the street infrastructure along the route. Users can view each route in further detail by seeing live reports occurring along the route, the details of the frequency of historical crime, cleanliness, and the street infrastructure along the route, and ratings and comments of users who utilized a shared route. 

Users can also bookmark used routes for future use or share their selected route with their contacts. Users are also able to rate, submit reports, or contribute to the discussion of a particular route. Users can also communicate through a broader forum to share issues related to safety, overarching concerns, observations, and recommendations related to different areas. Users also can access a list of safety resources to inform users of organizations that can help regarding events beyond the scope of the application. Lastly, users can make modifications to their profile including password changes, bookmarked routes, and setting alerts on/off. 


## Administrator

In our application, administrators primarily serve as moderators. They ensure that users are valid (e.g., through phone number verification), reducing DoS issues. They also review reported application issues, moderate the existing forums, and ban users who are abusing the system or reported by other users. In a future iteration, we may promote some users to a moderator role to reduce administrative load and separate these two functions.

# Epics


## Account Registration & Management - User, Administrator
Users can create and manage their accounts with security settings to best fit their desired experience with the application.

* As a user, I want to be able to create an account by using an email address, desired username, and password.
* As a user, I want to be able to use my username and password to log into the application
* As a user, I want to be able to change my password by providing my old password
* As a user, I want to be able to reset my password through email if I forget it
* As a user, I want to be able to manage my bookmarked frequently visited routes
* As a user, I want to be able to unblock routes

Administrators can adjust the security permissions of user roles and also have their own set of credentials.

* As an administrator, I want to be able to log in with pre-distributed credentials to log into the application
* As an administrator, I want to be able to grant/modify/revoke permissions of accounts
* As an administrator, I want to be able to view error logs of API failures
* As an administrator, I want to be able to adjust global notifications sent out across the application

## Scan the Heat Map - User

Any user, even non-authenticated users can visit our site to find safe areas for walkers. We do it using the concept called Heat Map.
A heat map uses the normal map of NYC and marks areas that are safe or unsafe based on using a variety of colors. This map will be static.

We also have an idea in Icebox that once we get crime data recorded on the website based on different time and locations, we can also have a filter on the map that will show safe areas based on the time of the day.

* As a user, I want to see a heat map overlay on the navigation screen so that I can identify safe and unsafe areas while choosing and while I'm on my route
* As a user, I want the heat map to be able to be toggled on or off
* As a user, I want to filter the heat map by historical and real-time safety metrics, such as crime data, lighting conditions, and cleanliness, so that I can focus on my most relevant safety concerns
* As a user, I want to zoom in and out of the heat map so that I can view safety conditions at different levels of granularity
* As a user, I want to know what times of the day are safer to visit different locations.


## Get an Optimal Route - User

Users can find and select their preferred route home based on historic crime data, infrastructure information, and reported live incidents. 

* As a user, I want to be able to input my starting location and destination
* As a user, I want to filter my route based on what I deem the most important (crime, cleanliness, infrastructure, recent activity)
* As a user, I want to be able to view a list of routes ordered by my filter and see incidents that have occurred on this route, ratings and comments
* As a user, I want to be able to view any live alert that affects a given route
* As a user, I want to be able to bookmark routes for future use 
* As a user, I want to be able to block routes from appearing again (e.g., if I personally find it unsafe)
* As a user, I want to be able to rate and contribute to the comments of a route at any given point of utilizing the application 
* As a user, I want to be able to share a route with my contacts

## Post to Forums - User, Administrator

Users will be able to participate in a discussion forum to share safety, concerns, observations, and recommendations related to different areas. This forum could allow posts to be ranked based on distance to the active route, relevance, and user reputation to ensure that the most useful information is highlighted. A karma system, similar to Reddit’s, will be implemented to reward users for providing valuable contributions, allowing higher-rated users to be more visible in discussions. Informal matching may also take place, which allows us to test the utility of this icebox feature.

* As a user, I want to post safely related concerns and observations so I can inform others about potential risks
* As a user, I want to upvote and downvote posts so that the most relevant information is prioritized
* As a user, I want to earn karma for posting helpful content so that my credibility increases within the community
* As a user, I want to filter forum posts by filters such as distance, recency, most upvoted, or most relevant so I can find useful information quickly
* As a user, I want to flag inappropriate or false reports so that the forum remains trustworthy and reliable
* As a user, I may also share new features I'm interested in using

The administrator will identify abuse of this forum and moderate it accordingly.
* As an administrator, I want to be able to access all forums and their contents to determine safety is at the forefront. 
* As an administrator, I want to be able to delete forums and modify the karma of the user responsible if ill use is determined. 
* As an administrator, I want to identify contributors that are contributing well to the system. 

## User Authentication - User, Administrator
Users tend to come from vulnerable populations, so as the functionality of our app expands, user authentication will be increasingly important for users to feel safe.
* As a user, I want to have a seamless experience when uploading required documents, as well as a clear timeline for resolution.
* As a user, I want to be able to report other users if I have an issue on a forum or eventually in a messaging/in person interaction.

Administrators can validate whether a user is a good user via a multitude of options, especially for the future matching functionality.
* As an administrator, I want to make sure that each user is unique in our system (e.g., by phone number) to mitigate DoS attacks.
* As an administrator, I want to make sure that initial users for our matching program have been verified through a manual method (e.g., a unique referral link created by an administrator on our team).
* As an administrator, I want to verify the user's identity by reviewing proofs of identity (e.g., driver’s license, voter registration, ID NYC) along with validation via photo-verification to ensure accountability for our future matching program.
* As an administrator, I want to check the user’s identity across common databases (e.g., criminal/sex offender databases) to ensure that the user is safe for our matching program.
* As an administrator, I want to be able to review cases where a user has reported another user, as well as accompanying documentation (e.g., email). 
* As an administrator, I want the capability to ban users permanently from the matching system (e.g., by list attaching to ID, phone number).

## Get Access to Resources - User
Users may need a way to connect with safety resources such as local organizations, law enforcement, or community support groups. The goal of this epic is to inform and provide users with a quick and reliable way to get direct access to trusted organizations that can provide support beyond what a community forum can offer.

* As a user, I want to browse a list of local safety organizations and authorities so that I can easily find help when needed
* As a user, I want to be able to search for safety resources by categories to find the most relevant information quickly (eg. emergency services, shelters, reporting centers)
* As a user, I want to see recommended resources based on my location so I can access nearby support services


## Report an Issue on Route - User, Administrator

When a user uses our safe route finder feature and is on the route and they notice a certain crime or notices some crime even when they are not using the app, once they are safe, they can report a live issue using our forms. This form data will be used to make sure the heat map feature gets updated and future routes will also count on this issue. We also have an idea in Icebox, that we will alert people on the same route if a certain crime happens near that route.

* As a user, I want to report crimes that are happening nearby so other people know about them.
* As a user, I want to get live updates if certain crimes are happening near me.


This epic focuses on safety reports from the community; similar to a professor overseeing students' work for legitimacy.  Enables administrators to maintain the integrity of the app’s safety data by evaluating reported incidents, cross reference with official sources or other user reports. Through this, administrators can ensure the safety data for the heatmap and more reliable routing. 
* As an administrator, I want to view all submitted safety reports in a centralized dashboard so I can efficiently process new reports in order of submission.
* As an administrator, I want to see detailed information about each report (location, time, type of incident, reporter history) so I can make informed decisions about report validity.
* As an administrator, I want to reject fraudulent or inappropriate reports and provide explanatory notes so that users understand why their reports weren't accepted
* As an administrator, I want to flag suspicious reporting patterns (like multiple reports from the same user in different locations) so we can identify and address potential system abuse.
* As an administrator, I want to add internal notes to user profiles when fraudulent reports are detected so we can track patterns of misuse over time


## Report an Issue with App - User, Administrator

This epic focuses on technical bug reporting and app functionality issues. When users encounter problems like the app crashing, map not loading correctly or route issues, they need a way to report these technical issues to the team to be fixed. This helps improve the app’s quality in the real world that tests do not catch. 
* As a user, I want to be able to report when the app crashes so developers can fix the bug. 
* As a user, I want to attach some sort of media like a screenshot to help show the IU glitches when deemed necessary. 
* As a user, I want to describe the steps to reproduce the issue so developers can help identify the cause.

The administrator will access these issues and integrate them into Zenhub, where they will be prioritized.
* As an administrator, I want to see the issue, what user the issue came from, and the impact.
* As an administrator, I want to flag users that seem to be abusing the system so their issues when applicable.
* As an administrator, I want to thank the user for their contribution to encourage them to do so in the future, especially when the issue was resolved.

## Live Alerts on Route - User
As a user, I want to know about what’s going on my route, but not stuff outside of it so I’m not overwhelmed.
* As a user, I want alerts based on reports from current members who have gone on a similar route, as well as police reports and other user-submitted apps such as Citizen.
* As a user, I want to be able to see exactly where the report has taken place, as well as at what time and what the issue was.
* As a user, I want to be able to adjust the recency of the reports as well as the distance from my route.
* As a user, I want to be able to choose the method through which I hear alerts (e.g., a ping, a voice over, muted).

