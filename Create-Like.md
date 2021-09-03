## Create a like:
### Input:
```
mutation {
  createLike(input: {
    userId: 6
    postId: 3
  }) {
    like {
      id
    }
    user{
      id
    }
    post{
      id
      content
		}
  }
}
```
### Result:
```
{
  "data": {
    "createLike": {
      "like": {
        "id": "3"
      },
      "user": {
        "id": "6"
      },
      "post": {
        "id": "3",
        "content": "This is my new post!"
      }
    }
  }
}
```