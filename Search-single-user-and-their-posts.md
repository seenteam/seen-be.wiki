## List single user:
### Input:
```
{
  user(id: 2) {
    id
    userName
    firstName
    lastName 
    email
    phoneNumber
    birthday
    posts{
      content
			}
  }
}
```
### Result:
```
{
  "data": {
    "user": {
      "id": "2",
      "userName": "username",
      "firstName": "Zach",
      "lastName": "Trokey",
      "email": "email@email.com",
      "phoneNumber": "456",
      "birthday": "1990-12-12T00:00:00Z",
      "posts": [
        {
          "content": "Post!"
        },
        {
          "content": "Post!"
        },
        {
          "content": "Post!"
        },
        {
          "content": "Post!"
        }
      ]
    }
  }
}
```
