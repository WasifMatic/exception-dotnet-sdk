
# Validation Error Exception

allOf composes BaseError + fieldErrors array

*This model accepts additional fields of type object.*

## Structure

`ValidationErrorException`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Status` | `int` | Required | HTTP status code (int) |
| `Code` | `string` | Required | Stable machine-readable error code (string) |
| `MessageProperty` | `string` | Required | - |
| `TraceId` | `string` | Required | - |
| `Meta` | [`Dictionary<string, ValidationErrorMeta>`](../../doc/models/containers/validation-error-meta.md) | Optional | This is Dictionary of a container for any-of cases. |
| `CorrelationId` | `string` | Optional | - |
| `FieldErrors` | [`List<FieldError>`](../../doc/models/field-error.md) | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "status": 50,
  "code": "code6",
  "message": "message8",
  "traceId": "traceId0",
  "fieldErrors": [
    {
      "isError": false,
      "field": "field2",
      "issue": "issue6",
      "meta": {
        "key0": "String8"
      },
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "meta": {
    "key0": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "correlationId": "correlationId8",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

