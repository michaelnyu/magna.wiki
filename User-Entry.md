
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


## List: POST /api/codes/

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