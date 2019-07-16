## Endpoints

| Endpoint       | Method | Description    |
|----------------|--------|----------------|
| /threads | GET    | Gets all Threads |
| /threads/{id} | GET    | Gets Thread by ID |
| /companies/{id}/thread | POST    | Create a new Thread for a company |
| /speakers/{id}/thread | POST    | Create a new Thread for a speaker |
| /threads/{id} | POST    | Add a comment to a Thread |
| /threads/{id}/subscirbers | GET | Get all subscribers for a Thread |
| /threads/{id}/subscirbers | POST | Add a subscriber to a Thread |
| /threads/{threadID}/subscirbers/{userID} | DELETE | Remove a subscriber from a Thread | 
