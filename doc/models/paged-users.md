
# Paged Users

*This model accepts additional fields of type object.*

## Structure

`PagedUsers`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Items` | [`List<User>`](../../doc/models/user.md) | Required | - |
| `Page` | `int` | Required | - |
| `PageSize` | `int` | Required | - |
| `Total` | `int` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "items": [
    {
      "id": "id8",
      "email": "email8",
      "age": 204,
      "isActive": false,
      "roles": [
        "roles8"
      ],
      "preferences": {
        "key0": "String5",
        "key1": "String4"
      },
      "profile": {
        "key1": "val1",
        "key2": "val2"
      },
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "page": 158,
  "pageSize": 246,
  "total": 138,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

