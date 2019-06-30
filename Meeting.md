## Endpoints

| Endpoint       | Method | Description     |
|----------------|--------|-----------------|
| /meetings      | GET    | Gets meetings   |
| /meeting       | POST   | Creates meeting |
| /meeting       | PUT    | Changes meeting |
| /meeting       | DELETE | Deletes meeting |
## Detailed description

**Path:** /meetings

**Method:** GET

**Auth:** member

**Query:**

- `event={Event}` meetings of this event. If empty gives all events;
- `team={Team}` meetings from a specific team. If empty gives general meetings.
- `participants={Member}` meetings where the member was present. If empty gives all;

**Response:**

```javascript
[{
  begin: Date,
  end: Date,
  place: String,
  minute: String, // aka ata
  participants: { members: [Member], companyReps: [CompanyRep] }
}]
```

**Status codes:**

| Code | Rule                                 |
|------|--------------------------------------|
| 401  | Unauthorized access                  |
| 400  | Event, Team or Member does not exist |
| 200  | Otherwise                            |

**Tests:**

1. Unauthorized access
    * Should return 401

2. No query
    * Should return all meetings;

3. Query with event specified
4. Query with team specified
5. Query with member specified
    * Should return all meetings of the specified parameter

6. Query with event, team and member specified
    * Should return all meetings of the specified event and team and member

7. Query with invalid Event
8. Query with invalid Team
9. Query with invalid Member
    * Should return 400
---

