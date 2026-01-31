# Users

```csharp
UsersApi usersApi = client.UsersApi;
```

## Class Name

`UsersApi`

## Methods

* [List Users](../../doc/controllers/users.md#list-users)
* [Create User](../../doc/controllers/users.md#create-user)
* [Get User](../../doc/controllers/users.md#get-user)


# List Users

```csharp
ListUsersAsync(
    int? page = 1,
    int? pageSize = 20)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `page` | `int?` | Query, Optional | **Default**: `1`<br><br>**Constraints**: `>= 1` |
| `pageSize` | `int?` | Query, Optional | **Default**: `20`<br><br>**Constraints**: `>= 1`, `<= 100` |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.PagedUsers](../../doc/models/paged-users.md).

## Example Usage

```csharp
int? page = 1;
int? pageSize = 20;
try
{
    ApiResponse<PagedUsers> result = await usersApi.ListUsersAsync(
        page,
        pageSize
    );
}
catch (ApiException e)
{
    Console.WriteLine(e.Message);
    if (e is AuthErrorException)
    {
       // TODO: Handle AuthErrorException exception here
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
| 401 | Unauthorized (missing/invalid token) | [`AuthErrorException`](../../doc/models/auth-error-exception.md) |
| 500 | Internal Server Error | [`ServerErrorException`](../../doc/models/server-error-exception.md) |


# Create User

```csharp
CreateUserAsync(
    Models.UserCreateRequest body)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `body` | [`UserCreateRequest`](../../doc/models/user-create-request.md) | Body, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.User](../../doc/models/user.md).

## Example Usage

```csharp
UserCreateRequest body = new UserCreateRequest
{
    Email = "email0",
    IsActive = true,
};

try
{
    ApiResponse<User> result = await usersApi.CreateUserAsync(body);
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
    if (e is ConflictErrorException)
    {
       // TODO: Handle ConflictErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request (validation/format issues) | [`ValidationErrorException`](../../doc/models/validation-error-exception.md) |
| 401 | Unauthorized (missing/invalid token) | [`AuthErrorException`](../../doc/models/auth-error-exception.md) |
| 409 | Conflict (duplicate, version conflict) | [`ConflictErrorException`](../../doc/models/conflict-error-exception.md) |


# Get User

```csharp
GetUserAsync(
    string userId)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `userId` | `string` | Template, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.User](../../doc/models/user.md).

## Example Usage

```csharp
string userId = "userId0";
try
{
    ApiResponse<User> result = await usersApi.GetUserAsync(userId);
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
    if (e is NotFoundErrorException)
    {
       // TODO: Handle NotFoundErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request (validation/format issues) | [`ValidationErrorException`](../../doc/models/validation-error-exception.md) |
| 401 | Unauthorized (missing/invalid token) | [`AuthErrorException`](../../doc/models/auth-error-exception.md) |
| 404 | Resource not found | [`NotFoundErrorException`](../../doc/models/not-found-error-exception.md) |

