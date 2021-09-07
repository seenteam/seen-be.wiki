## Top Flux:
### Input:
```
{
  topFlux{
  	userId 
    user{
      firstName
      lastName
    }
    count
  }
}
```
### Result:
```
{
  "data": {
    "topFlux": [
      {
        "userId": 1,
        "user": {
          "firstName": "Janella",
          "lastName": "King"
        },
        "count": 3
      },
      {
        "userId": 2,
        "user": {
          "firstName": "Titus",
          "lastName": "Wisozk"
        },
        "count": 1
      },
      {
        "userId": 3,
        "user": {
          "firstName": "Annalee",
          "lastName": "Flatley"
        },
        "count": 1
      }
    ]
  }
}

```