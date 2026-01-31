
# Card Payment

*This model accepts additional fields of type object.*

## Structure

`CardPayment`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Type` | `string` | Required | - |
| `Last4` | `string` | Required | **Constraints**: *Pattern*: `^[0-9]{4}$` |
| `CardBrand` | `string` | Required | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "type": "type6",
  "last4": "last40",
  "cardBrand": "cardBrand6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

