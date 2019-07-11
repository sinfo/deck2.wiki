## Endpoints

| Endpoint       | Method | Description    |
|----------------|--------|----------------|
| /items | GET    | Gets all items |
| /items | POST    | Creates item |
| /items/{id} | PUT | Changes item |
| /items/{id} | GET | Gets item |
| /items/{id} | DELETE | Deletes item |
| /items/{id}/image | POST | Changes items' image |

## Detailed description

**Path:** /route_example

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

