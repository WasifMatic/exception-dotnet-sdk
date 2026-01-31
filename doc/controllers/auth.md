# Auth

```csharp
AuthApi authApi = client.AuthApi;
```

## Class Name

`AuthApi`


# Login

:information_source: **Note** This endpoint does not require authentication.

```csharp
LoginAsync(
    Models.LoginRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`LoginRequest`](../../doc/models/login-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.LoginResponse](../../doc/models/login-response.md).

## Example Usage

```csharp
LoginRequest body = new LoginRequest
{
    Email = "email0",
    Password = "password0",
};

try
{
    ApiResponse<LoginResponse> result = await authApi.LoginAsync(body);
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
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request (validation/format issues) | [`ValidationErrorException`](../../doc/models/validation-error-exception.md) |
| 401 | Unauthorized (missing/invalid token) | [`AuthErrorException`](../../doc/models/auth-error-exception.md) |

