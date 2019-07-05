## Endpoints

| Endpoint       | Method | Description    |
|----------------|--------|----------------|
| /public/speakers | GET    | Get all speakers (no auth) |
| /public/speakers/{id} | GET    | Get speaker by id (no auth) |
| /speakers | GET    | Get all speakers |
| /speakers/{id} | GET    | Get speaker by id |
| /speakers| POST    | Create speaker |
| /speakers/{id}| PUT    | Modify speaker (not its participations) |
| /speakers/{id}/image/internal| POST    | Modify speaker's private image |
| /speakers/{id}/image/public/speaker| POST    | Modify speaker's public image |
| /speakers/{id}/image/public/company| POST    | Modify speaker's public company image |
| /speakers/{id}| DELETE    | Delete speaker |
| /speakers/{id}/participation| POST    | Add participation to speaker |
| /speakers/{id}/participation| PUT    | Modify participation of speaker |
| /speakers/{id}/participation/status/{type}| POST    | Advance status' state machine |
| /speakers/{id}/participation/status/{status}| PUT    | Modify status' state machine's state |