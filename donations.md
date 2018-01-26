
## Grading

#### `PUT /api/app/id/:id/review`
- Adds a review to the application
- Header: `Authorization: Bearer <access token>`
  - Only accessible by mod_grader or admin
- Request:
```json
{
  "score": "<score (int from 0 to 10)>"
}
```
- Response: Status 204

#### `PUT /api/app/id/:id/review/admin`
- Sets the acceptance status for an application
- Header: `Authorization: Bearer <access token>`
  - Only accessible by admin
- Request:
```json
{
  "accept": "<boolean>"
}
```
- Response: Status 204


## Team

#### `POST /api/app/team`
- Creates a new team application if app is submitted and not currerntly a part of a team
- Current user becomes the owner of the team
- Header: `Authorization: Bearer <access token>`
- Response: Status 201
```json
{
  "teamid": "<teamid>"
}
```