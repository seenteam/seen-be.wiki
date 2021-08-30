## Create a user:
### Input:
```
mutation {
  createUser(input: {
    userName: "myusername",
    firstName: "Bobby",
    lastName: "Shayan",
    phoneNumber: "123-123-1234",
    email: "example@example.com",
    birthday: "2013-07-16"
  }) {
    user {
      id
      userName
      firstName
      lastName 
      email
      phoneNumber
      birthday
    }
  }
}
```
### Result:
```
{
  "data": {
    "createUser": {
      "user": {
        "id": "6",
        "userName": "myusername",
        "firstName": "Bobby",
        "lastName": "Shayan",
        "email": "example@example.com",
        "phoneNumber": "123-123-1234",
        "birthday": "2013-07-16T06:00:00Z"
      }
    }
  }
}

```