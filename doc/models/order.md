
# Order

*This model accepts additional fields of type object.*

## Structure

`Order`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Id` | `string` | Required | - |
| `UserId` | `string` | Required | - |
| `Items` | [`List<OrderItem>`](../../doc/models/order-item.md) | Required | - |
| `Payment` | [`PaymentMethod`](../../doc/models/containers/payment-method.md) | Required | - |
| `CreatedAt` | `DateTime` | Required | - |
| `Metadata` | `Dictionary<string, string>` | Optional | - |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "id": "id2",
  "userId": "userId2",
  "items": [
    {
      "sku": "sku6",
      "quantity": 22,
      "unitPrice": 246,
      "exampleAdditionalProperty": {
        "key1": "val1",
        "key2": "val2"
      }
    }
  ],
  "payment": {
    "type": "Card",
    "last4": "last40",
    "cardBrand": "cardBrand6",
    "exampleAdditionalProperty": {
      "key1": "val1",
      "key2": "val2"
    }
  },
  "createdAt": "2016-03-13T12:52:32.123Z",
  "metadata": {
    "key0": "metadata9"
  },
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

