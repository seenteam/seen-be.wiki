## Posts for following fixed and flux with like count:
### Input:
```
{
getPostFromFixedFollowing(id: 2){
  id
  content
  likeCount
	}
getPostFromFluxFollowing(id: 2){
  id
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
        "content": "Chuck Norris can't test for equality because he has no equal.",
        "likeCount": 4
      },
      {
        "id": "2",
        "content": "Chuck Norris finished World of Warcraft.",
        "likeCount": 0
      },
      {
        "id": "3",
        "content": "Chuck Norris went out of an infinite loop.",
        "likeCount": 2
      },
      {
        "id": "4",
        "content": "Chuck Norris doesn't need the cloud to scale his applications, he uses his laptop.",
        "likeCount": 0
      },
      {
        "id": "5",
        "content": "Chuck Norris doesn't delete files, he blows them away.",
        "likeCount": 0
      },
      {
        "id": "6",
        "content": "Chuck Norris can binary search unsorted data.",
        "likeCount": 0
      },
      {
        "id": "7",
        "content": "Chuck Norris is immutable. If something's going to change, it's going to have to be the rest of the universe.",
        "likeCount": 0
      }
    ],
    "getPostFromFluxFollowing": []
  }
}
```