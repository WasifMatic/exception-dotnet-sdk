
# Metrics Response

*This model accepts additional fields of type object.*

## Structure

`MetricsResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Window` | [`Window`](../../doc/models/window.md) | Required | - |
| `Counters` | `Dictionary<string, int>` | Required | - |
| `Samples` | [`List<Sample>`](../../doc/models/sample.md) | Required | - |
| `Extras` | [`JsonValue5`](../../doc/models/containers/json-value-5.md) | Required | Free-form JSON value (object/array/string/number/boolean/null) |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "window": {
    "from": "2016-03-13T12:52:32.123Z",
    "to": "2016-03-13T12:52:32.123Z",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "counters": {
    "key0": 75,
    "key1": 76
  },
  "samples": [
    {
      "name": "name4",
      "value": 15.7,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "extras": {
    "key1": "val1",
    "key2": "val2"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

