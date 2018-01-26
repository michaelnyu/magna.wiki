Welcome to the magna wiki!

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
