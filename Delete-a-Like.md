## Delete a like:
### Input:
```
mutation {
  deleteLike(input: {
    userId: 6
    postId: 3
  }) {
    message
  }
}

```
### Result:
```
{
  "data": {
    "deleteLike": {
      "message": "Like Removed"
    }
  }
}
```