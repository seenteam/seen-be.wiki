## See a single users followers:
### Input:
```
{
  usersFollowers(id: 6){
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
    "usersFollowers": [
      {
        "id": "3",
        "userName": "username3",
        "firstName": "Regina",
        "lastName": "Casias"
      },
      {
        "id": "5",
        "userName": "username2",
        "firstName": "Regina",
        "lastName": "Casias"
      }
    ]
  }
}
```