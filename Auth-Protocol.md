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
  "uuid": "{uuid}",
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
