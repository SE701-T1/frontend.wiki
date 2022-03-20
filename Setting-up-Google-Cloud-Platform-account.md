
### Google Cloud Platform client ID
Calls to the Google API are made using a Client ID.

Per Google's developer terms of service, this Client ID should **not** be embedded in open-source software. Hence the Client ID used to call Google's API in order to verify the Google ID token is set as an environment variable in the login endpoint. You must create a google account and get your client ID and set it as an environment variable. Here is how: 

First, create your google account and then go to "APIs and services" > "Enabled APIs and services" > "Credentials" on [console.cloud.google.com](https://console.cloud.google.com/).


Take your client id here and copy it.

![image](https://user-images.githubusercontent.com/62087759/159154965-baf5b11d-c25c-4e9f-adaf-1768750a2c2e.png)


Then, go to Intellij and set it as an environment variable. 


![image](https://user-images.githubusercontent.com/62087759/159155040-853fd3d3-d337-4872-bed6-ab87b0301011.png)
![image](https://user-images.githubusercontent.com/62087759/159155062-4e61b418-721e-4d87-b4a3-705f06a0259e.png)
![image](https://user-images.githubusercontent.com/62087759/159155099-421e7c3a-e17f-4732-8a8c-02d366c2e7f0.png)

Then you're done. The variable will be used in the code like so: 


```public static final String CLIENT_ID = System.getenv("CLIENT_ID");```


See the UserController class for an example.
