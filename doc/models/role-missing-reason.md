
# Role Missing Reason

*This model accepts additional fields of type object.*

## Structure

`RoleMissingReason`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Required, Constant | **Value**: `"RoleMissing"` |
| `RequiredRole` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "type": "RoleMissing",
  "requiredRole": "requiredRole4",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

