## Endpoints

| Endpoint       | Method | Description    |
|----------------|--------|----------------|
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

**Path:** /companies/{id}/participation/status/step/{type}

**Method:** GET

**Auth:** AUTH_LEVEL

**Payload:**

```javascript
{
  some: "object",
  if: "applicable"
}
```

- All keys are mandatory
- `some` key has a string value with length > 0

**Parameters:**

**Response:**

```javascript
{
  response: "object"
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

