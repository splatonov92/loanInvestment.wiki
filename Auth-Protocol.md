## Registration
Request ``` url http://localhost:8080/register/```
```json
{
	"uuid": null,
    "data": {
      "login": "pavel",
      "password": "pass",
      "bguid": "{bGuid}",
      "dsignature": "{dSignature}"
    }
}
```
Response OK
```json
{
  "uuid": null,
  "data": null,
  "status": "OK"
}
```
Response BAD_REQUEST
```json
{
  "uuid": null,
  "data": null,
  "status": "BAD_REQUEST"
}
```
## Auth
Request ``` url http://localhost:8080/auth/```
```json
{
	"login" : "pavel",
	"password" : "pass"
}
```
Response OK
```json
{
  "uuid": "99e69e1e-e5c8-4054-9a8b-64ba3055ab03",
  "status": "OK",
  "data": {
    "id": "582f9a29398c9d457832fd61",
    "login": null,
    "bguid": null,
    "esignature": null
  }
}
```
Response BAD_REQUEST
```json
{
  "uuid": null,
  "status": "BAD_REQUEST"
}
```
