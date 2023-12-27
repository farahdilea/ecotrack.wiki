[OverView](https://github.com/farahdilea/ecotrack/wiki/Overview#environmental-monitoring-and-reporting-platform)
----------------------------------------------------------------------------

*  **User Registration & Login**

Individuals have the option to register accounts, customizing their EcoTrack interaction.
Profile configurations encompass defining thresholds and interests to tailor notification preferences.

Using :

1- POST /login API 
Description: User login.
Request Payload: email: User email & password: User password.

2- POST /add API
Description: Add a new user.
Request Payload:name: User name, email: User email, password: User password, location: User location and type: User type.

3- PUT /update/:user_id
Description: Update user information.
Request Params:
user_id: ID of the user to update.
Request Payload:
name: New name.
email: New email.
password: New password.
location: New location.

4- POST /addInterest/:user_id API
Description: Add interest for a specific user.
Request Params: user_id: ID of the user to add interest to.



----------------------------------------------------------------------------

* **Data Collection** 

> The data collection process can be through posts that  posted by registered users. The publications contain various information such as temperature, humidity, wind speed, water quality , and related to the date of post, also Mentioning the source of this information and the intended strategic location.
> After adding the post, the user can certainly update or delete it. 


----------------------------------------------------------------------------
* **Threshold Configurations and Alerts**

> Users have the ability to establish thresholds for various factories and areas of concern.

> Notifications are activated in accordance with user-defined thresholds and interests.

> Using POST /manualAlerts API.
Description: Manually trigger environmental alerts check for a specific user.
Request Payload:
user_id: ID of the user to check alerts for.
----------------------------------------------------------------------------
* **Educational Resources**

The API provides many educational resources that make the user aware of the events.

> user can get the resources based on the topic he wants, then will shown multiple resources and links related to this topic.

>only researchers and scientists allowed to add resources, to ensure the accuracy of the information, they push the resource link , topic  and a simple descreption about it.

----------------------------------------------------------------------------
*  **Chat System API:**

It provides endpoints to manage user interactions, allowing users to:

>Retrieve users sharing specific locations or interests.
>Initiate chats by sending messages between users.

----------------------------------------------------------------------------
* **Reports APIs:**

 allow users to manage reports, including functionalities to:

>Retrieve all existing reports.
>Add new reports by specifying the user ID, problem name, and description.
>Delete reports by providing the report ID.
>Edit existing reports with updated information

----------------------------------------------------------------------------
* **The Scoring System:**

 manages user scores based on their activities, providing functionalities to:

>Increment a user's score by 1 each time data is added.

----------------------------------------------------------------------------
* **Open Data Access**

 Provide  external APIs for researchers, scientists, and organizations to access 
 environmental data for a specific place that user can choose it from the map .

>Here examples of output from external API we use it : [External API's screenshots](https://docs.google.com/document/d/11kpFdPEzig3g0w7PQUM1hCOgccKea0i0b7y8wYXUnng/edit?usp=sharing)

