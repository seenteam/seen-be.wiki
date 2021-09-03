## Delete a like:
### Input:
```
mutation {
  deleteLike(input: {
    likeId: 1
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