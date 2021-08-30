## List single users:
### Input:
```
{
  user(id: 3) {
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
      "id": "3",
      "userName": "rcasias",
      "firstName": "Regina",
      "lastName": "Casias",
      "email": "r@email.com",
      "phoneNumber": "123-123-1234",
      "birthday": "2013-07-16T06:00:00Z",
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
