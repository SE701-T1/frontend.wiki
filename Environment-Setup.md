## Setting up Google OAuth

_Add steps here_

## Frontend

1. Create a file called `.env` in the root directory of the project that follows a similar template to the `.env.example` file. This template is also shown below.

```
REACT_APP_CLIENT_ID=the client id obtained from Google Developer console.
REACT_APP_BACKEND_ENDPOINT=http://localhost:8080
REACT_APP_BACKEND_SOCKETIO=http://localhost:8081
```

2. Replace the value of `REACT_APP_CLIENT_ID` with the client ID retrieved after setting up OAuth above.

## Backend


### Setting up Google Cloud Platform client ID


As per Google's Developer Terms of Service, the Client ID should not be embedded in open-source software. Hence the Client ID used to call Google's API, in order to verify the Google ID token, is set as an environment variable in the login endpoint. You must create a Google account (as explained by the instructions above, get your client ID and set it as an environment variable. Here is how: 

- First, create your Google account and then go to "APIs and services" > "Enabled APIs and services" > "Credentials" from the [Cloud Console](https://console.cloud.google.com/).

- Take your client ID from here and copy it.

![image](https://user-images.githubusercontent.com/62087759/159154965-baf5b11d-c25c-4e9f-adaf-1768750a2c2e.png)


- Then, go to IntelliJ and set it as an environment variable. 


![image](https://user-images.githubusercontent.com/62087759/159155040-853fd3d3-d337-4872-bed6-ab87b0301011.png)
![image](https://user-images.githubusercontent.com/62087759/159155062-4e61b418-721e-4d87-b4a3-705f06a0259e.png)
![image](https://user-images.githubusercontent.com/62087759/159155099-421e7c3a-e17f-4732-8a8c-02d366c2e7f0.png)

- That's it! The variable will be used in the code like so: 

```public static final String CLIENT_ID = System.getenv("CLIENT_ID");```

An example can be seen in the UserController class.
