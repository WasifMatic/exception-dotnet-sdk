
# User Create Request

*This model accepts additional fields of type object.*

## Structure

`UserCreateRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Email` | `string` | Required | - |
| `Age` | `int?` | Optional | - |
| `IsActive` | `bool?` | Optional | **Default**: `true` |
| `Roles` | `List<string>` | Optional | - |
| `Preferences` | [`Dictionary<string, UserCreateRequestPreferences>`](../../doc/models/containers/user-create-request-preferences.md) | Optional | This is Dictionary of a container for any-of cases. |
| `Profile` | [`JsonValue4`](../../doc/models/containers/json-value-4.md) | Optional | Free-form JSON value (object/array/string/number/boolean/null) |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "email": "email4",
  "isActive": true,
  "age": 240,
  "roles": [
    "roles6"
  ],
  "preferences": {
    "key0": "String1",
    "key1": "String2",
    "key2": "String3"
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

