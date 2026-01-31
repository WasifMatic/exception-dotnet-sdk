
# Coupon Descriptor

*This model accepts additional fields of type object.*

## Structure

`CouponDescriptor`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `Code` | `string` | Required | - |
| `DiscountPercent` | `int?` | Optional | **Constraints**: `>= 0`, `<= 100` |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "code": "code0",
  "discountPercent": 8,
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

