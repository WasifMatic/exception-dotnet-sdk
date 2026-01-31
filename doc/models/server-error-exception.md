
# Server Error Exception

Server error with optional debug payload (JSON)

*This model accepts additional fields of type object.*

## Structure

`ServerErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Status` | `int` | Required | HTTP status code (int) |
| `Code` | `string` | Required | Stable machine-readable error code (string) |
| `MessageProperty` | `string` | Required | - |
| `TraceId` | `string` | Required | - |
| `Meta` | [`Dictionary<string, ServerErrorMeta>`](../../doc/models/containers/server-error-meta.md) | Optional | This is Dictionary of a container for any-of cases. |
| `CorrelationId` | `string` | Optional | - |
| `Debug` | [`JsonValue7`](../../doc/models/containers/json-value-7.md) | Optional | Free-form JSON value (object/array/string/number/boolean/null) |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "status": 46,
  "code": "code0",
  "message": "message2",
  "traceId": "traceId4",
  "meta": {
    "key0": {
      "key1": "val1",
      "key2": "val2"
    },
    "key1": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "correlationId": "correlationId2",
  "debug": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

