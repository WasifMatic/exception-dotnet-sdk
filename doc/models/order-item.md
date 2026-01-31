
# Order Item

*This model accepts additional fields of type object.*

## Structure

`OrderItem`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Sku` | `string` | Required | - |
| `Quantity` | `int` | Required | **Constraints**: `>= 1` |
| `UnitPrice` | `int` | Required | **Constraints**: `>= 0` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "sku": "sku2",
  "quantity": 32,
  "unitPrice": 0,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

