## User Flux Following:
### Input:
```
 {
  userFluxFollowing(id: 3){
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
    "userFluxFollowing": [
      {
        "id": "2",
        "userName": "username",
        "firstName": "Zach",
        "lastName": "Trokey"
      }
    ]
  }
}
```