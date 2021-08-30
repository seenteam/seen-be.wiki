## Delete a user:
### Input:
```
mutation {
  deleteUser(input: {
    userId: 4
  }) {
    message
  }
}
```
### Result:
```
{
  "data": {
    "deleteUser": {
      "message": "Account Deleted!"
    }
  }
}

```