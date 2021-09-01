## Search a user with posts and followers:
### Input:
```
{
  user(id: 6) {
    id
    userName
    firstName
    lastName 
    email
    phoneNumber
    birthday
    posts{
      id
      content
	  }
    followers{ 
      friendId
    }
  }
}
```
### Result:
```
{
  "data": {
    "user": {
      "id": "6",
      "userName": "myusername",
      "firstName": "Bobby",
      "lastName": "Shayan",
      "email": "example@example.com",
      "phoneNumber": "123-123-1234",
      "birthday": "2013-07-16T06:00:00Z",
      "posts": [
        {
          "id": "12",
          "content": "This is my post!"
        }
      ],
      "followers": [
        {
          "friendId": 3
        },
        {
          "friendId": 3
        }
      ]
    }
  }
}
```