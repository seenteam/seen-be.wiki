## See a single users followers:
### Input:
```
{
  usersFollowers(id: 5){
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
    "usersFollowers": [
      {
        "userName": "username2",
        "firstName": "Regina",
        "lastName": "Casias"
      }
    ]
  }
}
```