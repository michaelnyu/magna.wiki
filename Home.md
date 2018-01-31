Welcome to the magna wiki!
# General Info:

## Donation EIN: 73-1710135
## Charity: Liberty in North Korea





## Submissions

### Submit Data

#### `POST /api/submit`
- Creates a new user submission
- This endpoint is called every time somebody wants to submit an entry

- Request: 
```json
{
  "text": "<string>",
  "song_service": "<int>",
  "song_id": "<string>",
  "donation_amount": "<int>",
}
```
- Response: Status 201

### Accessing Data

#### `GET /api/latestnondonors`
- Returns latest 10 non donors submissions

- Response: Status 200
```json
{
   "submissions": [
      {
        "text": "<string>",
        "song_service": "<int>",
        "song_id": "<string>",
        "donation_amount": "<int>",
      },
    ]
}
```

#### `GET /api/topdonors`
- Returns top 5 GREATEST donors & donations

- Response: Status 200
```json
{
   "submissions": [
      {
        "text": "<string>",
        "song_service": "<int>",
        "song_id": "<string>",
        "donation_amount": "<int>",
      },
    ]
}
```

#### `GET /api/lastdonors`
- Returns 5 latest donors

- Response: Status 200
```json
{
   "submissions": [
      {
        "text": "<string>",
        "song_service": "<int>",
        "song_id": "<string>",
        "donation_amount": "<int>",
      },
    ]
}
```