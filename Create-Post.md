## Create a post:
### Input:
```
mutation {
  createPost(input: {
    content: "This is my post!"
    userId: 6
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
    "createPost": {
      "post": {
        "content": "This is my post!",
        "id": "12"
      },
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