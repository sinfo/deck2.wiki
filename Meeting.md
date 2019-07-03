## Endpoints

| Endpoint       | Method | Description     |
|----------------|--------|-----------------|
| /meetings      | GET    | Gets meetings   |
| /meeting       | POST   | Creates meeting |
| /meeting       | PUT    | Changes meeting |
| /meeting       | DELETE | Deletes meeting |

<details><summary>GET /meetings</summary>
<p>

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
</p>
</details>
<details><summary>POST /meetings</summary>
<p>

**Auth:** member

**Payload:**

```javascript
[{
  team: Team, (optional)
  thread: Thread, (optional)
  begin: Date,
  end: Date, (optional)
  place: String, (optional)
  minute: String, // aka ata (optional)
  participants: { members: [Member], companyReps: [CompanyRep] } (optional)
}]
```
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

| Code | Rule                                                       |
|------|------------------------------------------------------------|
| 401  | Unauthorized access                                        |
| 400  | Invalid begin date, end date, participants, team or thread |
| 201  | Otherwise                                                  |

**Tests:**

1. Unauthorized access
    * Should return 401

2. Meeting with invalid begin date
3. Meeting with invalid end date
4. Meeting with invalid participant
5. Meeting with invalid team
6. Meeting with invalid thread
7. Meeting with both team and thread
    * Should return 400

8. Simple meeting (without optional fields)
9. Simple meeting with team
10. Simple meeting with thread
11. Meeting with place, minute and participants
    * Should the created meeting (without team or thread)

</p>
</details>
<details><summary>PUT /meetings</summary>
<p>

**Auth:** member

**Payload:**

```javascript
[{
  team: Team, (optional)
  thread: Thread, (optional)
  begin: Date,
  end: Date, (optional)
  place: String, (optional)
  minute: String, // aka ata (optional)
  participants: { members: [Member], companyReps: [CompanyRep] } (optional)
}]
```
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

| Code | Rule                                                       |
|------|------------------------------------------------------------|
| 401  | Unauthorized access                                        |
| 400  | Invalid begin date, end date, participants, team or thread |
| 201  | Otherwise                                                  |

**Tests:**

1. Unauthorized access
    * Should return 401

2. Meeting with invalid begin date
3. Meeting with invalid end date
4. Meeting with invalid participant
5. Meeting with invalid team
6. Meeting with invalid thread
7. Meeting with both team and thread
    * Should return 400

8. Simple meeting (without optional fields)
9. Simple meeting with team
10. Simple meeting with thread
11. Meeting with place, minute and participants
    * Should the created meeting (without team or thread)

</p>
</details>
<details><summary>DELETE /meetings</summary>
<p>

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
</p>
</details>