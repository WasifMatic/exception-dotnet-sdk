
# Order Create Request

*This model accepts additional fields of type object.*

## Structure

`OrderCreateRequest`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `UserId` | `string` | Required | - |
| `Items` | [`List<OrderItem>`](../../doc/models/order-item.md) | Required | **Constraints**: *Minimum Items*: `1` |
| `Payment` | [`PaymentMethod`](../../doc/models/containers/payment-method.md) | Required | - |
| `Coupon` | [`OrderCreateRequestCoupon`](../../doc/models/containers/order-create-request-coupon.md) | Optional | This is a container for any-of cases. |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "userId": "userId4",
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
  "coupon": "String1",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

