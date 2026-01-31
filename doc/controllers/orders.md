# Orders

```csharp
OrdersApi ordersApi = client.OrdersApi;
```

## Class Name

`OrdersApi`


# Create Order

```csharp
CreateOrderAsync(
    Models.OrderCreateRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`OrderCreateRequest`](../../doc/models/order-create-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.Order](../../doc/models/order.md).

## Example Usage

```csharp
OrderCreateRequest body = new OrderCreateRequest
{
    UserId = "userId6",
    Items = new List<OrderItem>
    {
        new OrderItem
        {
            Sku = "sku6",
            Quantity = 22,
            UnitPrice = 246,
        },
    },
    Payment = PaymentMethod.FromCardPayment(
        new CardPayment
        {
            Type = "Card",
            Last4 = "last40",
            CardBrand = "cardBrand6",
        }
    ),
};

try
{
    ApiResponse<Order> result = await ordersApi.CreateOrderAsync(body);
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is ValidationErrorException)
    {
       // TODO: Handle ValidationErrorException exception here
    }
    if (e is AuthErrorException)
    {
       // TODO: Handle AuthErrorException exception here
    }
    if (e is DomainErrorException)
    {
       // TODO: Handle DomainErrorException exception here
    }
    if (e is ServerErrorException)
    {
       // TODO: Handle ServerErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request (validation/format issues) | [`ValidationErrorException`](../../doc/models/validation-error-exception.md) |
| 401 | Unauthorized (missing/invalid token) | [`AuthErrorException`](../../doc/models/auth-error-exception.md) |
| 422 | Unprocessable Entity (domain rule failures) | [`DomainErrorException`](../../doc/models/domain-error-exception.md) |
| 500 | Internal Server Error | [`ServerErrorException`](../../doc/models/server-error-exception.md) |

