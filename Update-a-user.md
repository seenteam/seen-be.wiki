## Update a user:
### Input:
```
mutation {
  updateUser(input: {
    userId: 2
    userName: "username"
    firstName: "Zach"
    lastName: "Trokey"
    phoneNumber: "123-123-1234"
    email: "email@email.com"
    birthday: "2013-07-16"
  }) {
    user {
      id
      userName 
      firstName
      lastName 
      phoneNumber
      email 
      birthday
	}
 }
}
```
### Result:
```
{
  "data": {
    "updateUser": {
      "user": {
        "id": "2",
        "userName": "username",
        "firstName": "Zach",
        "lastName": "Trokey",
        "phoneNumber": "123-123-1234",
        "email": "email@email.com",
        "birthday": "2013-07-16T06:00:00Z"
      }
    }
  }
}
```