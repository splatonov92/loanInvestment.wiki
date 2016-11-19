## Registration
Request ```http://localhost:8080/register```
```json
{
	"data":
	{
	    "login": "pavel",
	    "password": "pass",
	    "bguid": "asdasdasdasdasdasdasd",
	    "dsignature": "hgcfgvhbkjhgjhkjvhb"
	}
}
```
Response OK
```json
{
  "status": "OK"
}
```
Response BAD_REQUEST
```json
{
  "status": "BAD_REQUEST"
}
```
## Auth
Request ```http://localhost:8080/auth```
```json
{
	"login" : "pavel",
	"password" : "pass"
}
```
Response OK
```json
{
  "status": "OK",
  "uuid": "78929526-c0d7-4605-81b8-1e0ea1aaccf6",
  "data": "{clientId}"
}
```
Response BAD_REQUEST
```json
{
  "status": "BAD_REQUEST"
}
```
