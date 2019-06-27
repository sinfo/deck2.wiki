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

## Detailed description

**Path:** /public/companies

**Method:** GET

**Auth:** none

**Query:**

- `event={Event/all}` with participation on this event (or on all events)
- `partner={true/false}` are (not) partners

**Response:**

```javascript
[{
  name: String,
  description: String,
  imgs: [String],
  site: String,
  participations: [{
    event: Event,
    partner: Boolean
  }]
}]
```

**Notes:**

The response should carry only companies that have at least one ANNOUNCED participation,
and have the participations' field filtered by ANNOUNCED status.

**Status codes:**

| Code | Rule    |
|------|---------|
| 400 | Wrong type on query (only `partners`) |
| 200 | Otherwise |

**Tests:**

1. No query, no companies announced

Should return an empty array if no companies have been announced on the current event.

2. No query

Should return all companies that have been announced on the current event.

3. No query, companies with multiple participations, some ANNOUNCED, others not

Should return all companies with at least one ANNOUNCED participation,
and have the participations' field filtered (only ANNOUNCED participations).

4. Event on query

Should return all companies that have been announced on the specified event.

5. Partner `true` on query

Should return an array with all the companies that
are announced in the current event, and are registered as partners.

6. Partner `false` on query

Same as 2.

7. Bad query

Bad event: Should return an empty array, as the event specified in the query does
not match any of the registered ones.

Bad partners: 400 status code if the partners field is not boolean.

---

**Path:** /companies

**Method:** GET

**Auth:** none or member

**Query:**

- `event={Event/all}` with participation on this event (or on all events)
- `partner={true/false}` are (not) partners
- `member={Member}` contacted by this user 

**Parameters:**

- `value` must be an integer.

**Response:**

```javascript
[{
  name: String,
  description: String,
  imgs: {
    internal: String,
    vectorial: [String]
  },
  site: String,
  employers: [CompanyRep],
  billingInfo: {
    name: String,
    address: String,
    tin: String, // tax identification number (NIF)
  }
  participations: [{
    event: Event
    member: Member,
    status: ['SUGGESTED', 'SELECTED', 'ON_HOLD', 'CONTACTED', 'IN_CONVERSATIONS', 'ACCEPTED', 'REJECTED', 'GIVEN_UP', 'ANNOUNCED'],
    communications: [Thread],
    subscribers: [Member],
    billing: Billing,
    package: Package,
    confirmed: Date,
    partner: Boolean,
    notes: String,
  }],
}]
```

**Notes:**

When the request is not authenticated, the response should carry only
companies that are ANNOUNCED. Otherwise, should return all companies
with a participation in the _current_ event (by default).

**Status codes:**

| Code | Rule    |
|------|---------|
| 400 | Wrong type on query (only `partners`) |
| 200 | Otherwise |

**Tests:**

1. No authentication, no query, no companies announced

Should return an empty array if no companies have been announced on the current event.

2. No authentication, no query

Should return all companies that have been announced on the current event.

3. No authentication, event on query

Should return all companies that have been announced on the specified event.

4. No authentication, partner `true` on query

Should return an array with all the companies that
are announced in the current event, and are registered as partners.

5. No authentication, partner `false` on query

Same as 2.

6. No authentication, member on query

Should return all companies contacted by the specified member on the current event
(that have been announced).

7. No authentication, bad query

Bad event: Should return an empty array, as the event specified in the query does
not match any of the registered ones.

Bad partners: 400 status code if the partners field is not boolean.

Bad member: Should return an empty array, as the member specified in the query does
not match any of the registered ones.

8. Member authentication, no query

Should return all companies with a participation on the current event.

9. Member authentication, event on query

Should return all companies with a participation on the specified event.

10. Member authentication, partner `true` on query

Should return an array with all the companies with a participation on the current event,
and are registered as partners.

11. Member authentication, partner `false` on query

Same as 8.

12. Member authentication, member on query

Should return all companies contacted by the specified member on the current event.

---

**Path:** /companies/{id}

**Method:** GET

**Auth:** none or member

**Parameters:**

- `id` is a String

**Response:**

```javascript
{
  name: String,
  description: String,
  imgs: {
    internal: String,
    vectorial: [String]
  },
  site: String,
  employers: [CompanyRep],
  billingInfo: {
    name: String,
    address: String,
    tin: String, // tax identification number (NIF)
  }
  participations: [{
    event: Event
    member: Member,
    status: ['SUGGESTED', 'SELECTED', 'ON_HOLD', 'CONTACTED', 'IN_CONVERSATIONS', 'ACCEPTED', 'REJECTED', 'GIVEN_UP', 'ANNOUNCED'],
    communications: [Thread],
    subscribers: [Member],
    billing: Billing,
    package: Package,
    confirmed: Date,
    partner: Boolean,
    notes: String,
  }],
}
```

**Notes**

`id` corresponds to an `_id` index of mongodb.

When the request is not authenticated, the company should just be returned if
it has been ANNOUNCED on at least one event. In that case, the `participations` field
should be filtered to only show ANNOUNCED participations.

**Status codes:**

| Code | Rule    |
|------|---------|
| 404 | Specific object not found |
| 200 | Otherwise |

**Tests:**

1. No authentication, no companies

Should return a 404 status code.

2. No authentication, companies without ANNOUNCED participations

Should return a 404 status code.

3. 

---

**Path:** /route_example/{value}

**Method:** GET

**Auth:**

**Payload:**

**Parameters:**

- `value` must be an integer.

**Response:**

```javascript
{
  response: "object"
}
```

**Status codes:**

| Code | Rule    |
|------|---------|
| 404 | Specific object not found |
| 200 | Otherwise |

**Tests:**

- 1st test title

_This_ should happen when _this_ and _this_ happens.

- 2nd test title

---

**Path:** /companies/{id}/participation/status/step/{type}

**Method:** GET

**Auth:** member

- All keys are mandatory
- `some` key has a string value with length > 0

**Parameters:**

- type: 0 < integer < 4

**Response:**

```javascript
{
  company: Company,
  event: Event,
  state: String
}
```

**Notes**

The status of a participation follows a state machine, represented in the diagram bellow.

[[/images/status.svg|state machine]]

The type of step is represented in the diagram by a number.

**Status codes:**

| Code | Rule    |
|------|---------|
| 404 | Specific object not found |
| 200 | Otherwise |

**Tests:**

- 1st test title

_This_ should happen when _this_ and _this_ happens.

- 2nd test title

---

**Path:** /route_example/{value}

**Method:** GET

**Auth:**

**Payload:**

**Parameters:**

- `value` must be an integer.

**Response:**

```javascript
{
  response: "object"
}
```

**Status codes:**

| Code | Rule    |
|------|---------|
| 404 | Specific object not found |
| 200 | Otherwise |

**Tests:**

- 1st test title

_This_ should happen when _this_ and _this_ happens.

- 2nd test title

