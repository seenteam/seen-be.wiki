## Search users that are following you:
### Input:
```
{
  userFollowing(id: 5){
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
    "userFollowing": [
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