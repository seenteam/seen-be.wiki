## Create Connection (Follower)):
### Input:
```
mutation {
  createFollower(input: {
    userId: 3
    friendId: 6
  }) {
    followerInfo {
      id
      userName
      firstName
      lastName 
      email
      phoneNumber
      birthday
    }
    userInfo {
      id
      userName
      firstName
      lastName 
      email
      phoneNumber
      birthday
		}
    errors
    followerId
  }
}
```
### Result:
```
{
  "data": {
    "createFollower": {
      "followerInfo": {
        "id": "6",
        "userName": "myusername",
        "firstName": "Bobby",
        "lastName": "Shayan",
        "email": "example@example.com",
        "phoneNumber": "123-123-1234",
        "birthday": "2013-07-16T06:00:00Z"
      },
      "userInfo": {
        "id": "3",
        "userName": "username3",
        "firstName": "Regina",
        "lastName": "Casias",
        "email": "regcas@email.com",
        "phoneNumber": "123-123-1234",
        "birthday": "2013-07-16T06:00:00Z"
      },
      "errors": [],
      "followerId": 19
    }
  }
}
```