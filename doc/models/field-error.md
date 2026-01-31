
# Field Error

*This model accepts additional fields of type object.*

## Structure

`FieldError`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `IsError` | `bool?` | Optional | - |
| `Field` | `string` | Required | - |
| `Issue` | `string` | Required | - |
| `Meta` | [`Dictionary<string, FieldErrorMeta>`](../../doc/models/containers/field-error-meta.md) | Optional | This is Dictionary of a container for any-of cases. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "isError": false,
  "field": "field6",
  "issue": "issue4",
  "meta": {
    "key0": "String2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

