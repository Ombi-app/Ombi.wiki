## ## 
**Endpoint: "/request"**

## Get Requests ##

##### HTTP Method: `GET` #####
##### Summary `Gets all current requests` ##### 
##### Parameters: `None` ######
##### Example: `http://localhost:52038/api/v1/request/` ######
##### Returns JsonArray ######

```
[
  {
    "id": 1,
    "providerId": 295693,
    "imdbId": "tt3874544",
    "overview": "A story about how a new baby's arrival impacts a family, told from the point of view of a delightfully unreliable narrator, a wildly imaginative 7 year old named Tim.",
    "title": "The Boss Baby",
    "posterPath": "/2B78dT7Bs8HhtpgcljOWlsaX5I6.jpg",
    "releaseDate": "2017-03-23T00:00:00",
    "released": true,
    "type": 1,
    "status": "Released",
    "approved": false,
    "requestedUsers": [],
    "requestedDate": "2017-04-16T21:23:46.1782162Z",
    "releaseYear": "2017",
    "available": false,
    "admin": false,
    "issueId": 0,
    "qualities": null,
    "episodes": null,
    "denied": false,
    "deniedReason": null,
    "rootFolders": null,
    "hasRootFolders": false,
    "currentRootPath": null
  },
  {
    "id": 2,
    "providerId": 321612,
    "imdbId": "tt2771200",
    "overview": "A live-action adaptation of Disney's version of the classic 'Beauty and the Beast' tale of a cursed prince and a beautiful young woman who helps him break the spell.",
    "title": "Beauty and the Beast",
    "posterPath": "/tWqifoYuwLETmmasnGHO7xBjEtt.jpg",
    "releaseDate": "2017-03-16T00:00:00",
    "released": true,
    "type": 1,
    "status": "Released",
    "approved": false,
    "requestedUsers": [],
    "requestedDate": "2017-04-16T21:23:47.1647662Z",
    "releaseYear": "2017",
    "available": false,
    "admin": false,
    "issueId": 0,
    "qualities": null,
    "episodes": null,
    "denied": false,
    "deniedReason": null,
    "rootFolders": null,
    "hasRootFolders": false,
    "currentRootPath": null
  }
]
```


## Get Requests with paging ##

##### HTTP Method: `GET` #####
##### Summary `Gets all current requests` ##### 
##### Parameters: `count(int), position(int)` ######
##### Example: `http://localhost:52038/api/v1/request/1/0`(1 item, from 0 position) ######
##### Returns Json ######
```
[
  {
    "id": 1,
    "providerId": 295693,
    "imdbId": "tt3874544",
    "overview": "A story about how a new baby's arrival impacts a family, told from the point of view of a delightfully unreliable narrator, a wildly imaginative 7 year old named Tim.",
    "title": "The Boss Baby",
    "posterPath": "/2B78dT7Bs8HhtpgcljOWlsaX5I6.jpg",
    "releaseDate": "2017-03-23T00:00:00",
    "released": true,
    "type": 1,
    "status": "Released",
    "approved": false,
    "requestedUsers": [],
    "requestedDate": "2017-04-16T21:23:46.1782162Z",
    "releaseYear": "2017",
    "available": false,
    "admin": false,
    "issueId": 0,
    "qualities": null,
    "episodes": null,
    "denied": false,
    "deniedReason": null,
    "rootFolders": null,
    "hasRootFolders": false,
    "currentRootPath": null
  }
]
```

## Search Requests ##

##### HTTP Method: `GET` #####
##### Endpoint: `/search` #####
##### Summary `Searches all requests` ##### 
##### Parameters: `searchTerm(string)` ######
##### Example: `http://localhost:52038/api/v1/request/search/Boss` ######
##### Returns Json ######
```
[
  {
    "id": 1,
    "providerId": 295693,
    "imdbId": "tt3874544",
    "overview": "A story about how a new baby's arrival impacts a family, told from the point of view of a delightfully unreliable narrator, a wildly imaginative 7 year old named Tim.",
    "title": "The Boss Baby",
    "posterPath": "/2B78dT7Bs8HhtpgcljOWlsaX5I6.jpg",
    "releaseDate": "2017-03-23T00:00:00",
    "released": true,
    "type": 1,
    "status": "Released",
    "approved": false,
    "requestedUsers": [],
    "requestedDate": "2017-04-16T21:23:46.1782162Z",
    "releaseYear": "2017",
    "available": false,
    "admin": false,
    "issueId": 0,
    "qualities": null,
    "episodes": null,
    "denied": false,
    "deniedReason": null,
    "rootFolders": null,
    "hasRootFolders": false,
    "currentRootPath": null
  }
]
```



## Create Request ##
##### HTTP Method: `POST` ####
##### Summary `Updates a single request` #####
##### Parameters `Required: All parameters (you should perform a GET and submit the full body with the changes` ######
##### Example: `http://localhost:52038/api/v1/request/` ######
##### Returns: `Nothing` ######



## Delete a request ##
##### HTTP Method: `DELETE` #####
##### Summary: `Delete a single request` #####
##### Parameters: `requestId(int)` ######
##### Example: `http://localhost:52038/api/v1/request/1` ######
##### Returns: `Nothing` ######
