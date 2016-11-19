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

```