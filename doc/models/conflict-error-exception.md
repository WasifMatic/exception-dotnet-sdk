
# Conflict Error Exception

*This model accepts additional fields of type object.*

## Structure

`ConflictErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Status` | `int` | Required | HTTP status code (int) |
| `Code` | `string` | Required | Stable machine-readable error code (string) |
| `MessageProperty` | `string` | Required | - |
| `TraceId` | `string` | Required | - |
| `Meta` | [`Dictionary<string, ConflictErrorMeta>`](../../doc/models/containers/conflict-error-meta.md) | Optional | This is Dictionary of a container for any-of cases. |
| `CorrelationId` | `string` | Optional | - |
| `ConflictKey` | `string` | Optional | - |
| `ExistingId` | `string` | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "status": 206,
  "code": "code8",
  "message": "message0",
  "traceId": "traceId2",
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
  "correlationId": "correlationId0",
  "conflictKey": "conflictKey8",
  "existingId": "existingId2",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

