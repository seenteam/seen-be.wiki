## Search users that are following you:
### Input:
```
{
  userFollowing(id: 3){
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
    "following": [
      {
        "userName": "myusername",
        "firstName": "Bobby",
        "lastName": "Shayan"
      },
      {
        "userName": "username2",
        "firstName": "Regina",
        "lastName": "Casias"
      },
      {
        "userName": "myusername",
        "firstName": "Bobby",
        "lastName": "Shayan"
      }
    ]
  }
}

```