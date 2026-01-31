# Reports

```csharp
ReportsApi reportsApi = client.ReportsApi;
```

## Class Name

`ReportsApi`


# Get Metrics

```csharp
GetMetricsAsync(
    DateTime from,
    DateTime to)
```

## Parameters

| Parameter | Type | Tags | Description |
|  --- | --- | --- | --- |
| `from` | `DateTime` | Query, Required | - |
| `to` | `DateTime` | Query, Required | - |

## Response Type

This method returns an [`ApiResponse`](../../doc/api-response.md) instance. The `Data` property of this instance returns the response data which is of type [Models.MetricsResponse](../../doc/models/metrics-response.md).

## Example Usage

```csharp
DateTime from = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind);
DateTime to = DateTime.ParseExact("2016-03-13T12:52:32.123Z", "yyyy'-'MM'-'dd'T'HH':'mm':'ss.FFFFFFFK",
        provider: CultureInfo.InvariantCulture,
        DateTimeStyles.RoundtripKind);
try
{
    ApiResponse<MetricsResponse> result = await reportsApi.GetMetricsAsync(
        from,
        to
    );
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
    if (e is PermissionErrorException)
    {
       // TODO: Handle PermissionErrorException exception here
    }
}
```

## Errors

| HTTP Status Code | Error Description | Exception Class |
|  --- | --- | --- |
| 400 | Bad Request (validation/format issues) | [`ValidationErrorException`](../../doc/models/validation-error-exception.md) |
| 401 | Unauthorized (missing/invalid token) | [`AuthErrorException`](../../doc/models/auth-error-exception.md) |
| 403 | Forbidden (authenticated but not allowed) | [`PermissionErrorException`](../../doc/models/permission-error-exception.md) |

