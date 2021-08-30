## Update a post:
### Input:
```
mutation {
  updatePost(input: {
    content: "This is my new post!"
    postId: 3
  }) {
    post {
      content
      id
    }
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
    "updatePost": {
      "post": {
        "content": "This is my new post!",
        "id": "3"
      },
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