# Get Client Info
### Request
```http://localhost:8080/clients ```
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

# AcceptInvestment
``` http://localhost:8080/clients/investment?clientId=582f9a29398c9d457832fd61 ```
### Request 
``` json
{
	"uuid" : "15a963a8-6cd8-45f9-abf5-e3d8b5a4a266",
	"data" : "{investmentId}"
}
```

### Response
```json
{
  "status": "OK",
  "uuid": "15a963a8-6cd8-45f9-abf5-e3d8b5a4a266",
  "data": {
    "id": "582ff9e8398c9d4874a220a7",
    "investor": "582f9a29398c9d457832fd61",
    "borrower": "582ff76a398c9d487416f647",
    "risk": 0,
    "acceptInvestor": true,
    "acceptBorrower": false
  }
}
```

# CreateInvestment
``` http://localhost:8080/investments ```
### Request
```json
{
	"data":{
		"investor" : "582f9a29398c9d457832fd61",
		"borrower" : "582ff76a398c9d487416f647",
		"sum" : 99778.12
	}
}
```

### Response
```json
{
  "status": "OK"
}
```