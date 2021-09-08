## Posts for following fixed and flux with like count:
### Input:
```
{
getPostFromFixedFollowing(id: 2){
  id
  userId
  	user{
  	firstName
    lastName
  	}
  content
  likeCount
	}
getPostFromFluxFollowing(id: 2){
  id
  userId
  user {
    firstName
    lastName
  }
  content
  likeCount
	}
}
```
### Result:
```
{
  "data": {
    "getPostFromFixedFollowing": [
      {
        "id": "1",
        "userId": 1,
        "user": {
          "firstName": "Janella",
          "lastName": "King"
        },
        "content": "Chuck Norris can't test for equality because he has no equal.",
        "likeCount": 4
      },
      {
        "id": "2",
        "userId": 1,
        "user": {
          "firstName": "Janella",
          "lastName": "King"
        },
        "content": "Chuck Norris finished World of Warcraft.",
        "likeCount": 0
      },
      {
        "id": "3",
        "userId": 1,
        "user": {
          "firstName": "Janella",
          "lastName": "King"
        },
        "content": "Chuck Norris went out of an infinite loop.",
        "likeCount": 2
      },
      {
        "id": "4",
        "userId": 1,
        "user": {
          "firstName": "Janella",
          "lastName": "King"
        },
        "content": "Chuck Norris doesn't need the cloud to scale his applications, he uses his laptop.",
        "likeCount": 0
      },
      {
        "id": "5",
        "userId": 1,
        "user": {
          "firstName": "Janella",
          "lastName": "King"
        },
        "content": "Chuck Norris doesn't delete files, he blows them away.",
        "likeCount": 0
      },
      {
        "id": "6",
        "userId": 1,
        "user": {
          "firstName": "Janella",
          "lastName": "King"
        },
        "content": "Chuck Norris can binary search unsorted data.",
        "likeCount": 0
      },
      {
        "id": "7",
        "userId": 1,
        "user": {
          "firstName": "Janella",
          "lastName": "King"
        },
        "content": "Chuck Norris is immutable. If something's going to change, it's going to have to be the rest of the universe.",
        "likeCount": 0
      }
    ],
    "getPostFromFluxFollowing": []
  }
}
```