
# Scope Missing Reason

*This model accepts additional fields of type object.*

## Structure

`ScopeMissingReason`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Required, Constant | **Value**: `"ScopeMissing"` |
| `RequiredScope` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "type": "ScopeMissing",
  "requiredScope": "requiredScope2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

