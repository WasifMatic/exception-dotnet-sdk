
# Permission Error Exception

oneOf error reasons to test oneOf selection

*This model accepts additional fields of type object.*

## Structure

`PermissionErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Status` | `int` | Required | HTTP status code (int) |
| `Code` | `string` | Required | Stable machine-readable error code (string) |
| `MessageProperty` | `string` | Required | - |
| `TraceId` | `string` | Required | - |
| `Meta` | [`Dictionary<string, PermissionErrorMeta>`](../../doc/models/containers/permission-error-meta.md) | Optional | This is Dictionary of a container for any-of cases. |
| `CorrelationId` | `string` | Optional | - |
| `Reason` | [`PermissionErrorReason`](../../doc/models/containers/permission-error-reason.md) | Required | This is a container for one-of cases. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "status": 126,
  "code": "code0",
  "message": "message2",
  "traceId": "traceId4",
  "reason": {
    "type": "RoleMissing",
    "requiredRole": "requiredRole4",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "meta": {
    "key0": {
      "key1": "val1",
      "key2": "val2"
    },
    "key1": {
      "key1": "val1",
      "key2": "val2"
    },
    "key2": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "correlationId": "correlationId2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

