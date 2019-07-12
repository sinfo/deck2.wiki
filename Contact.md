## Endpoints

| Endpoint       | Method | Description    |
|----------------|--------|----------------|
| /contacts | GET    | Gets all Contacts |
| /contacts | POST    | Create Contact |
| /contacts/{id} | GET    | Get Contact by id |
| /contacts/{id} | PUT    | Modify Contact |
| /contacts/{id} | DELETE    | Delete Contact |
| /contacts/{id}/phones | POST    | Add phone to a specific Contact |
| /contacts/{id}/phones/{phone-id} | PUT    | Modify specific phone from a specific Contact |
| /contacts/{id}/phones/{phone-id} | DELETE    | Delete specific phone from a specific Contact |
| /contacts/{id}/mails | POST    | Add mail to a specific Contact |
| /contacts/{id}/mails/{mail-id} | PUT    | Modify specific mail from a specific Contact |
| /contacts/{id}/mails/{mail-id} | DELETE    | Delete specific mail from a specific Contact |