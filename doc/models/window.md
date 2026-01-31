
# Window

*This model accepts additional fields of type object.*

## Structure

`Window`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `From` | `DateTime` | Required | - |
| `To` | `DateTime` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "from": "2016-03-13T12:52:32.123Z",
  "to": "2016-03-13T12:52:32.123Z",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

