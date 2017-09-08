# Concept

The basic concept of the API is to retrieve a identity token from the `/new` route and save this identity somewhere. If the identity token is lost there is no other way to get the identity and you lose your points. How the user saves the identity is up to him or the program it uses.

# Authentication

If you got the identity token set the `X-JWT-Token` header on the requests that need authentication.

# Api Routes
### Create New Identity: `/new`
**Method:** GET

**Response:**
```
{
  "token":"your-new-login-token"
}
```
**Codes:**
* **200 (StatusOK)**: Everything is ok and the identity will be in the response body
* **400 (StatusBadRequest)**: There was a error and the response body will be empty