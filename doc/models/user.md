
# User

*This model accepts additional fields of type object.*

## Structure

`User`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | - |
| `Email` | `string` | Required | - |
| `Age` | `int?` | Optional | **Constraints**: `>= 0` |
| `IsActive` | `bool` | Required | - |
| `Roles` | `List<string>` | Required | - |
| `Preferences` | [`Dictionary<string, UserPreferences>`](../../doc/models/containers/user-preferences.md) | Required | This is Dictionary of a container for any-of cases. |
| `Profile` | [`JsonValue2`](../../doc/models/containers/json-value-2.md) | Optional | Free-form JSON value (object/array/string/number/boolean/null) |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "id6",
  "email": "email0",
  "age": 220,
  "isActive": false,
  "roles": [
    "roles0",
    "roles9"
  ],
  "preferences": {
    "key0": "String5",
    "key1": "String6"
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
```

