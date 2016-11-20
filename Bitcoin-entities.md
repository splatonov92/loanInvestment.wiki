Generate api_code:

Request: 

```
   http://localhost:1337/bitcoin_supporter/api/api_code?name=&email=&url=&description=
   (desctription is optional)
```

response: 

```
   {"api_code": "7b22568e-a027-665d-b364-22fa0b1ba78b"}
```

***

Create wallet:

request: 

```
http://localhost:1337/bitcoin_supporter/api/create_wallet?password=BuKqbyoSUulzyaSbLb7o&api_code=7b22568e-a027-665d-b364-22fa0b1ba78b
```

response: 

```
{
   "public_key" : "044b8e7541a204e37ddf18553dce0f5f49bf0d5ca3150fca6acb5e8c30e006dbfd89eb0b274eaae2150d9caf7b3714b54a4db385a5365c5d739a4fe3ee69bd3665", 
   "private_key": "5Kd7qyzCvTbvAsPogirc2J8g9wjejhbgK2Tzw3iFdYJiWaSfjyr", 
   "guid": "70e49f83-246b-4e35-8bf0-3cd1e1d43f09", 
   "address": "1N9NFYikmKdm3nXwosGq95r2HqYmjE9KWV"
}
```