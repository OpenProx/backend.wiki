# Concept

The basic concept of the API is to retrieve a identity token from the `/new` route and save this identity somewhere. If the identity token is lost there is no other way to get the identity and you lose your points. How the user saves the identity is up to him or the program it uses.

If you got your identity token you can now start and get proxies that you should check. If you run a **GET** request on the `/check` route you will receive a token that identifies this request together with the IP, Port and Protocol the proxy that you should check uses. You then check the given proxy and **POST** the result back on the `/check` route. The post body should contain a JSON object containing the token from the former request, a bool if the proxy is alive and the ms it took to respond and access a site.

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
----
### Get User Stats: `/user`
**Method:** GET _(Auth Required)_

**Response:**
```
{
  "submitted": 0,
  "checked": 1,
  "points": 10
}
```
**Codes:**
* **200 (StatusOK)**: Everything is ok and the user stats will be in the response body
* **401 (StatusUnauthorized)**: X-JWT-Token header missing or token corrupt
----
### Submit Proxies: `/submit`
**Method:** POST _(Auth Required)_

**Post Body:**
```
{
  "proxies": ["123.13.234.41:3192", "..."]
}
```

**Response:**
```
```

**Codes:**
* **200 (StatusOK)**: Everything is ok. Proxies will be checked and you will be rewarded for working ones.
----
### Get Checkable Proxy: `/check`
**Method:** GET _(Auth Required)_

**Response:**
```
{
  "token": "check-token",
  "ip": "217.182.76.229",
  "port": 8888,
  "protocol": "Http"
}
```
**Codes:**
* **200 (StatusOK)**: Everything is ok and the user stats will be in the response body
* **401 (StatusUnauthorized)**: X-JWT-Token header missing or token corrupt
* **404 (StatusNotFound)**: No proxy needs to be checked. Please wait a moment.
----
### Submit Proxy Check Result: `/check`
**Method:** POST _(Auth Required)_

**Post Body:**
```
{
  "token": "check-token",
  "alive": true,
  "ms": 1341
}
```

**Response:**
```
```

**Codes:**
* **200 (StatusOK)**: Everything is ok. Proxy check results will be evaluated and you will be rewarded.