
# Domain Error Exception

Domain rule violations (anyOf for detail shapes)

*This model accepts additional fields of type object.*

## Structure

`DomainErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Status` | `int` | Required | HTTP status code (int) |
| `Code` | `string` | Required | Stable machine-readable error code (string) |
| `MessageProperty` | `string` | Required | - |
| `TraceId` | `string` | Required | - |
| `Meta` | [`Dictionary<string, DomainErrorMeta>`](../../doc/models/containers/domain-error-meta.md) | Optional | This is Dictionary of a container for any-of cases. |
| `CorrelationId` | `string` | Optional | - |
| `Detail` | [`DomainErrorDetail`](../../doc/models/containers/domain-error-detail.md) | Optional | This is a container for any-of cases. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "status": 98,
  "code": "code2",
  "message": "message4",
  "traceId": "traceId6",
  "meta": {
    "key0": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "correlationId": "correlationId4",
  "detail": "String1",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

