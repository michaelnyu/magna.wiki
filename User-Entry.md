
## Model

### User Entry
```
{
        name = models.CharField(max_length=100)
	text = models.CharField(max_length=255)
	donation = models.IntegerField(default=0)
	votes = models.IntegerField(default=0)
	character = JSONField(default={})

	created_at = models.DateTimeField(auto_now_add=True)
	updated_at = models.DateTimeField(auto_now=True)
}
```

***


## POST /api/entries/
### create user entry

### Request
```
{
    "body": JSON.stringify({
        "name": string,
        "text": string,
        "donation": number,
        "votes": number,
        "character": JSONObject
     })
}
```

## GET /api/entries/
### get all user entry

### Response
```
[
   {
        "name": string,
        "text": string,
        "donation": number,
        "votes": number,
        "character": JSONObject
        "created_at": DateTimeField (string),
        "updated_at": DateTimeField (string)
   }, ...
]
```

## GET /api/name/:name
### get user entry by name

### Response
```
[
   {
        "name": string,
        "text": string,
        "donation": number,
        "votes": number,
        "character": JSONObject
        "created_at": DateTimeField (string),
        "updated_at": DateTimeField (string)
   }, ...
]
```
## GET /api/donations/
### get total donations

### Response
```
{
   "total": number
}
```

