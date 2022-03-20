## Abstract Process

We are using Google OAuth to easily authenticate users into our application. Listed below are the steps of the authenticating process.

* When the user clicks on the 'Sign in with Google' button on the main screen of our React application (`/login`), they are redirected to a page where they can enter their Google credentials.
* If the credentials are successful, Google provides the application with an `id_token` which is a JWT token that identifies our user. 
* Thereafter, this token is sent to the backend server, where we verify the authenticity of the JWT using the Google library.
  * If the token is invalid, it is discarded and an HTTP status code of 401 is returned.
  * If the token is valid, further checks are done using the user's email address to ensure whether the user has logged in previously
    * If no, then new resources are created for the user such as a new `User` entity instance.
    * Thereafter, a custom JWT is created by our system and returned back to the client, so it can be attached with the subsequent requests. An HTTP status code of 200 is returned.

A subset of this process is illustrated using the diagram below.

<p align="center">
<img src="https://user-images.githubusercontent.com/39754888/159116964-88ef1856-116e-4455-b898-86323ed5fea3.png"/>
</p>

## Implementation Details

### AuthContextProvider

The responsibility of `AuthContextProvider` is to ensure that only the authenticated users can get access to the restricted parts of the website. 

When a user logs into the application from the `Login` page component, we invoke the `setTokenId` method in the `onSuccess` callback which takes the JWT given to us by Google. When the token ID is updated in `AuthContextProvider` using `setTokenId`, there will be a backend call to `/api/users/login`. In this, the backend would generate an internal custom JWT and return it to the client application. This JWT is then persisted from `AuthContextProvider` using the local storage of the browser, so it can be transferred in the subsequent requests.

When the backend validates a JWT, the frontend application changes the global `axios` object so that all outgoing requests are attached with an `authorization` header.

### AuthRoute

We are using the `AuthRoute` component (along with `<Outlet/>`) to display routes that require user authentication. This component uses the context mentioned above to check whether the user has been authenticated.

### Endpoints

- **GET:/api/validate**
  - Authorization Header: token
  - Response
    - 201 No Content: when the token is valid
    - 401 Unauthorized: when the token is invalid