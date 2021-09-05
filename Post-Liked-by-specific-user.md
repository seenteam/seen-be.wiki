## Post Liked by specific user:
### Input:
```
 {
  usersLikedPosts(id: 6){
    id 
	}
}
```
### Result:
```
{
  "data": {
    "usersLikedPosts": [
      {
        "id": "3"
      },
      {
        "id": "3"
      },
      {
        "id": "3"
      }
    ]
  }
}
```