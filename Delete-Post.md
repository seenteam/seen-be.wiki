## Delete a post:
### Input:
```
mutation {
  deletePost(input: {
    postId: 6
  }) {
    message 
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
    "deletePost": {
      "message": "Post Deleted!",
      "user": {
        "id": "3",
        "userName": "username1",
        "firstName": "Regina",
        "lastName": "Casias",
        "email": "r@email.com",
        "phoneNumber": "123-123-1234",
        "birthday": "2013-07-16T06:00:00Z"
      }
    }
  }
}

```