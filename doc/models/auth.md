
# Auth

*This model accepts additional fields of type object.*

## Structure

`Auth`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Scheme` | `string` | Required | - |
| `Reason` | [`AuthReason2`](../../doc/models/containers/auth-reason-2.md) | Required | This is a container for one-of cases. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "scheme": "scheme6",
  "reason": "String9",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

