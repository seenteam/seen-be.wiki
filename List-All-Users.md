## List all users:
### Input:
```
{
  users {
    id
    userName
    firstName
    lastName 
    email
    phoneNumber
    birthday
  }
}
```
### Result:
```
{
  "data": {
    "users": [
      {
        "id": "2",
        "userName": "username",
        "firstName": "Zach",
        "lastName": "Trokey",
        "email": "email@email.com",
        "phoneNumber": "456",
        "birthday": "1990-12-12T00:00:00Z"
      },
      {
        "id": "3",
        "userName": "rcasias",
        "firstName": "Regina",
        "lastName": "Casias",
        "email": "r@email.com",
        "phoneNumber": "123-123-1234",
        "birthday": "2013-07-16T06:00:00Z"
      },
      {
        "id": "5",
        "userName": "reginacasias",
        "firstName": "Regina",
        "lastName": "Casias",
        "email": "reg@e.com",
        "phoneNumber": "123-123-1234",
        "birthday": "2013-07-16T06:00:00Z"
      },
      {
        "id": "4",
        "userName": "regcasias",
        "firstName": "Regina",
        "lastName": "Casias",
        "email": "regcas@email.com",
        "phoneNumber": "123-123-1234",
        "birthday": "2013-07-16T06:00:00Z"
      }
    ]
  }
}
```
