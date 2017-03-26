Whenever the the user navigates to the main page, a function is invoked which provides to the angular global scope a user's logged in status and user data if available. To access the user data, a request is made to the server to ensure that the user has been authenticated. Authentication requires a JSON web token. 

Logging in makes use of github's OAuth protocol. 