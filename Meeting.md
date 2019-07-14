## Endpoints

| Endpoint                      | Method | Description                |
|-------------------------------|--------|----------------------------|
| /meetings                     | GET    | Gets meetings              |
| /events/meeting               | POST   | Creates meeting in event   |
| /teams/{id}/meeting           | POST   | Creates meeting in team    |
| /threads/{id}/meeting         | POST   | Creates meeting in thread  |
| /meeting/{id}                 | PUT    | Changes meeting            |
| /events/meeting/{id}          | DELETE | Deletes meeting from event |
| /teams/{team_id}/meeting/{id} | DELETE | Deletes meeting from team  |
