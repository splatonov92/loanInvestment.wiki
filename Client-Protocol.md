# Get Client Info
### Request
```http://localhost:8080/clients```

```json
{
	"uuid" : "c4eaab0b-4012-4e18-b5fa-fb122e03b35a",
	"data" : "5830141b398c9d86c705baab"
}
```
### Response
```json
{
  "status": "OK",
  "uuid": "c4eaab0b-4012-4e18-b5fa-fb122e03b35a",
  "data": {
    "id": "{clientId}",
    "login": "pavel",
    "propositions": [
      {
        "id": "58301464398c9d86c705baad",
        "title": "Test1",
        "disc": "olololololo",
        "sum": 1.12,
        "closed": false
      },
      {
        "id": "5830146b398c9d86c705baae",
        "title": "Test2",
        "disc": "olololololo",
        "sum": 1.12,
        "closed": false
      }
    ],
    "bguid": "asdasdasdasdasdasdasd",
    "esignature": "hgcfgvhbkjhgjhkjvhb"
  }
}
```