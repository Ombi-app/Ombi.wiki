## URL ##

All API endpoints are based off of `/api/v1/`. As in, if you access Ombi via `http://localhost:3579`, the API root would be `http://localhost:3579/api/v1/`. 

## Authentication ##

All requests made to the API endpoint require the API Key authentication using the `Authorization` header with the value being `Bearer {YourLoginToken}`


## Logging In ##

To log in you need to call the endpoint `/token/` with the following body in a `POST` request.

**Method:** `POST`    
**Url:** `http://localhost:3579/api/v1/token`  
**Body:**
```
{
    "username" : "YourUsername",
    "password" : "YourPassword"
}
```

**Response:**
```
{
  "access_token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJodHRw3i8vc2NoZW1hcy54bWxzb2FwLm9yZy93cy8yMDA1LzA1L2lkZW50aXR5L2NsYWltcy9uYW1lIjoiYSIsImh0dHA6Ly9zY2hlbWFzLm1pY3Jvc29mdC5jb20vd3yvMjAwOC8wNi9pZGVudGl0eS9jbGFpbXMvcm9sZSI6IkFkbWluIiwibmJmIjoxNDkxOTk2NjExLCJleHAiOjE0OTE5OTY5MTEsImlzcyI6IkRlbW9Jc3N1ZXIiaCJhdWQiOiJEZW1vQXVkaWVuY2UifQ.fg7y2Okk1FFQhIQbztvqGskZ7pql7vFeeTMZkvgEFR0",
  "expires_in": 300
}
```

The above `access_token` can be used to authenticate all other requests.

## Endpoints ##
* [Request](https://github.com/tidusjar/Ombi/wiki/API---Requests)
* [Status](https://github.com/tidusjar/Ombi/wiki/API-Status)