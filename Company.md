## Endpoints

| Endpoint       | Method | Description    |
|----------------|--------|----------------|
| /public/companies | GET    | Get all companies (no auth) |
| /public/companies/{id} | GET    | Get company by id (no auth) |
| /companies | GET    | Get all companies |
| /companies/{id} | GET    | Get company by id |
| /companies| POST    | Create company |
| /companies/{id}| PUT    | Modify company (not its participations) |
| /companies/{id}| DELETE    | Delete company |
| /companies/{id}/participation| POST    | Add participation to company |
| /companies/{id}/participation| PUT    | Modify company's participation |
| /companies/{id}/participation/status/step/{type}| PUT    | Advance status' state machine |
| /companies/{id}/participation/status/{status}| PUT    | Modify status' state machine's state |

