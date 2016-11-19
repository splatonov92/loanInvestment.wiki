# Create
```PUT http://localhost:8080/clients/582f9a29398c9d457832fd61/propositions```
### Request
```json
{
	"uuid": "20f25f1e-4506-4cda-9365-13cd3b3c7e18",
	"data": 
	{
		"id":null,
		"title" : "Test",
		"disc" : "olololololo",
		"sum" : "1.12"
	}
}
```
### Response
```json
{
  "uuid": "20f25f1e-4506-4cda-9365-13cd3b3c7e18",
  "status": "OK"
}
```

# Close
```POST http://localhost:8080/clients/582f9a29398c9d457832fd61/propositions/582fc325398c9d0608e396ff ```
### Request
```json
{
	"uuid" : "b1c0bf32-b8eb-46af-8721-4e0d869ee755",
	"isClosed" : "true"
}
```

### Responce
```java
{
  "uuid": "b1c0bf32-b8eb-46af-8721-4e0d869ee755",
  "status": "OK"
}
```
# Delete
``` DELETE http://localhost:8080/clients/582f9a29398c9d457832fd61/propositions/582fc325398c9d0608e396ff?uuid=b1c0bf32-b8eb-46af-8721-4e0d869ee755```
### Response
```json
{
  "uuid": "b1c0bf32-b8eb-46af-8721-4e0d869ee755",
  "status": "OK"
}
```
# Search
```GET http://localhost:8080/propositions?uuid=ff39e3d7-c08e-4453-8f99-0632e4bfde08```
### Response
```json
{
  "uuid": "5a0a34a1-1f2f-4e9d-a2ec-5b8b10d1678d",
  "status": "OK",
  "data": {
    "582fe78c398c9d2e89c7dbfc": {
      "first": "582f9a29398c9d457832fd61",
      "second": {
        "id": "582fe78c398c9d2e89c7dbfc",
        "title": "Test1",
        "disc": "olololololo",
        "sum": 1.12,
        "closed": false
      }
    },
    "582fc459398c9d0608e39700": {
      "first": "582f9a29398c9d457832fd61",
      "second": {
        "id": "582fc459398c9d0608e39700",
        "title": "Test",
        "disc": null,
        "sum": 1.12,
        "closed": false
      }
    }
  }
}
```