## Delete  connection (follower):
### Input:
```
mutation {
  deleteFollower(input: {
    connectionId: 1
  }) {
    message
  }
}
```
### Result:
```
{
  "data": {
    "deleteFollower": {
      "message": "Your connection has been deleted!"
    }
  }
}

```