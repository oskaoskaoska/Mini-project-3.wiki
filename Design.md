# Design
## Storage
We store our data in CSV files on the backend that we then parse server side to handle any requests that need access to this data we have 2 files one for users and another one for timetable entries. So each instance of a class in a week will have its own entry which contains the date and time that it starts and the duration and is also linked to the user so we can fetch all the timetable entries belonging to a user quite easily. The CSV file format is shown below.
### User 
|field|datatype|usage|
| --- | --- | --- |
|username|String|The username of the user also used to identify the user|
|password|String|The users password use to verify their identity|
|role|String|The users role E.g undergraduate or lecturer|
### Timetable Entries
|field|datatype|usage|
| --- | --- | --- |
|username|String|Used to link the specific entry to the specific user|
|module|String|The module the class is associated with|
|weekday|Int|The weekday the class is on used as an integer for simplicity starting with 0 as Monday|
|start_time|Int|The time of which the class starts on the given day as an integer such as "1600" representing 4pm|
|duration|Int|The duration of the class in minutes|


## Auth
When the user submits the login form and the username and password are a match the server will return a cookie called "username" which just stores the users username and can be used to maintain state and allow the server to provide the correct data even if a page is reloaded. On any further requests the cookie is attached to the request to the server which allows the server to provide the correct data for the user that is requesting it.If somebody attempts to access the "/timetable" route and they are not logged in they are redirected to the login page.