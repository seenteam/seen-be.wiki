## Users who like specific post:
### Input:
```
{
  postLikes(id: 3){
    id
    userName 
    firstName 
    lastName
	}
}
```
### Result:
```
{
  "data": {
    "postLikes": [
      {
        "id": "6",
        "userName": "myusername",
        "firstName": "Bobby",
        "lastName": "Shayan"
      },
      {
        "id": "6",
        "userName": "myusername",
        "firstName": "Bobby",
        "lastName": "Shayan"
      },
      {
        "id": "6",
        "userName": "myusername",
        "firstName": "Bobby",
        "lastName": "Shayan"
      }
    ]
  }
}
```