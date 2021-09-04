## Delete  connection (follower):
### Input:
```
mutation {
  deleteFollower(input: {
    userId: 6
    followerId: 3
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