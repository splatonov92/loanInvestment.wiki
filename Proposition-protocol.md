# Create
```http://localhost:8080/clients/propositions?clientId=5830141b398c9d86c705baab```
### Request
```json
{
	"uuid": "25bbbcc8-cd42-49f4-83a8-81f3c08683ed",
	"data": 
	{
		"title" : "Test2",
		"disc" : "olololololo",
		"sum" : "1.12"
	}
}
```
### Response
```json
{
  "status": "OK",
  "uuid": "25bbbcc8-cd42-49f4-83a8-81f3c08683ed"
}
```

# Close
```http://localhost:8080/clients/propositions/close?clientId=afsdfeverfer```
### Request
```json
{
	"uuid" : "b1c0bf32-b8eb-46af-8721-4e0d869ee755",
	"data" : "adfsggfxfchgvhbjh"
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
```http://localhost:8080/clients/propositions/delete?clientId=5830141b398c9d86c705baab```
### Request
```json
{
	"uuid" : "25bbbcc8-cd42-49f4-83a8-81f3c08683ed",
	"data" : "58301464398c9d86c705baad"
}
```
### Response
```json
{
  "uuid": "b1c0bf32-b8eb-46af-8721-4e0d869ee755",
  "status": "OK"
}
```
# Search
```http://localhost:8080/propositions/search```

### Request
```json
{
	"uuid" : "78929526-c0d7-4605-81b8-1e0ea1aaccf6",
	"data" : "5830141b398c9d86c705baab"
}
```
### Response
```json
{
  "status": "OK",
  "uuid": "78929526-c0d7-4605-81b8-1e0ea1aaccf6",
  "data": [
    {
      "first": "5830141b398c9d86c705baab",
      "second": {
        "id": "58301464398c9d86c705baad",
        "title": "Test1",
        "disc": "olololololo",
        "sum": 1.12,
        "closed": false
      }
    },
    {
      "first": "5830141b398c9d86c705baab",
      "second": {
        "id": "5830146b398c9d86c705baae",
        "title": "Test2",
        "disc": "olololololo",
        "sum": 1.12,
        "closed": false
      }
    }
  ]
}
```