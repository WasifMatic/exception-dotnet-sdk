
# Getting Started with Copilot Exception Handling Test API

## Introduction

Spec designed to test code-sample exception handling and response-schema selection.
Includes 400/401/etc. errors and schemas covering string/int/boolean/object/array/map/json/oneOf/anyOf/allOf/null.

## Install the Package

If you are building with .NET CLI tools then you can also use the following command:

```bash
dotnet add package ExceptionSDK --version 1.0.0
```

You can also view the package at:
https://www.nuget.org/packages/ExceptionSDK/1.0.0

## Initialize the API Client

**_Note:_** Documentation for the client can be found [here.](https://www.github.com/WasifMatic/exception-dotnet-sdk/tree/1.0.0/doc/client.md)

The following parameters are configurable for the API Client:

| Parameter | Type | Description |
|  --- | --- | --- |
| Timeout | `TimeSpan` | Http client timeout.<br>*Default*: `TimeSpan.FromSeconds(30)` |
| HttpClientConfiguration | [`Action<HttpClientConfiguration.Builder>`](https://www.github.com/WasifMatic/exception-dotnet-sdk/tree/1.0.0/doc/http-client-configuration-builder.md) | Action delegate that configures the HTTP client by using the HttpClientConfiguration.Builder for customizing API call settings.<br>*Default*: `new HttpClient()` |
| LogBuilder | [`LogBuilder`](https://www.github.com/WasifMatic/exception-dotnet-sdk/tree/1.0.0/doc/log-builder.md) | Represents the logging configuration builder for API calls |
| BearerAuthCredentials | [`BearerAuthCredentials`](https://www.github.com/WasifMatic/exception-dotnet-sdk/tree/1.0.0/doc/auth/oauth-2-bearer-token.md) | The Credentials Setter for OAuth 2 Bearer token |

The API client can be initialized as follows:

### Code-Based Initialization

```csharp
using CopilotExceptionHandlingTestApi.Standard;
using CopilotExceptionHandlingTestApi.Standard.Authentication;
using Microsoft.Extensions.Logging;

namespace ConsoleApp;

CopilotExceptionHandlingTestApiClient client = new CopilotExceptionHandlingTestApiClient.Builder()
    .BearerAuthCredentials(
        new BearerAuthModel.Builder(
            "AccessToken"
        )
        .Build())
    .LoggingConfig(config => config
        .LogLevel(LogLevel.Information)
        .RequestConfig(reqConfig => reqConfig.Body(true))
        .ResponseConfig(respConfig => respConfig.Headers(true))
    )
    .Build();
```

### Configuration-Based Initialization

```csharp
using CopilotExceptionHandlingTestApi.Standard;
using Microsoft.Extensions.Configuration;

namespace ConsoleApp;

// Build the IConfiguration using .NET conventions (JSON, environment, etc.)
var configuration = new ConfigurationBuilder()
    .AddJsonFile("config.json")
    .AddEnvironmentVariables() // [optional] read environment variables
    .Build();

// Instantiate your SDK and configure it from IConfiguration
var client = CopilotExceptionHandlingTestApiClient
    .FromConfiguration(configuration.GetSection("CopilotExceptionHandlingTestApi"));
```

See the [Configuration-Based Initialization](https://www.github.com/WasifMatic/exception-dotnet-sdk/tree/1.0.0/doc/configuration-based-initialization.md) section for details.

## Authorization

This API uses the following authentication schemes.

* [`bearerAuth (OAuth 2 Bearer token)`](https://www.github.com/WasifMatic/exception-dotnet-sdk/tree/1.0.0/doc/auth/oauth-2-bearer-token.md)

## List of APIs

* [Users](https://www.github.com/WasifMatic/exception-dotnet-sdk/tree/1.0.0/doc/controllers/users.md)
* [Orders](https://www.github.com/WasifMatic/exception-dotnet-sdk/tree/1.0.0/doc/controllers/orders.md)
* [Auth](https://www.github.com/WasifMatic/exception-dotnet-sdk/tree/1.0.0/doc/controllers/auth.md)
* [Reports](https://www.github.com/WasifMatic/exception-dotnet-sdk/tree/1.0.0/doc/controllers/reports.md)

## SDK Infrastructure

### Configuration

* [Configuration-Based Initialization](https://www.github.com/WasifMatic/exception-dotnet-sdk/tree/1.0.0/doc/configuration-based-initialization.md)
* [HttpClientConfiguration](https://www.github.com/WasifMatic/exception-dotnet-sdk/tree/1.0.0/doc/http-client-configuration.md)
* [HttpClientConfigurationBuilder](https://www.github.com/WasifMatic/exception-dotnet-sdk/tree/1.0.0/doc/http-client-configuration-builder.md)
* [LogBuilder](https://www.github.com/WasifMatic/exception-dotnet-sdk/tree/1.0.0/doc/log-builder.md)
* [LogRequestBuilder](https://www.github.com/WasifMatic/exception-dotnet-sdk/tree/1.0.0/doc/log-request-builder.md)
* [LogResponseBuilder](https://www.github.com/WasifMatic/exception-dotnet-sdk/tree/1.0.0/doc/log-response-builder.md)
* [ProxyConfigurationBuilder](https://www.github.com/WasifMatic/exception-dotnet-sdk/tree/1.0.0/doc/proxy-configuration-builder.md)

### HTTP

* [HttpCallback](https://www.github.com/WasifMatic/exception-dotnet-sdk/tree/1.0.0/doc/http-callback.md)
* [HttpContext](https://www.github.com/WasifMatic/exception-dotnet-sdk/tree/1.0.0/doc/http-context.md)
* [HttpRequest](https://www.github.com/WasifMatic/exception-dotnet-sdk/tree/1.0.0/doc/http-request.md)
* [HttpResponse](https://www.github.com/WasifMatic/exception-dotnet-sdk/tree/1.0.0/doc/http-response.md)
* [HttpStringResponse](https://www.github.com/WasifMatic/exception-dotnet-sdk/tree/1.0.0/doc/http-string-response.md)

### Utilities

* [ApiException](https://www.github.com/WasifMatic/exception-dotnet-sdk/tree/1.0.0/doc/api-exception.md)
* [ApiResponse](https://www.github.com/WasifMatic/exception-dotnet-sdk/tree/1.0.0/doc/api-response.md)
* [ApiHelper](https://www.github.com/WasifMatic/exception-dotnet-sdk/tree/1.0.0/doc/api-helper.md)
* [CustomDateTimeConverter](https://www.github.com/WasifMatic/exception-dotnet-sdk/tree/1.0.0/doc/custom-date-time-converter.md)
* [UnixDateTimeConverter](https://www.github.com/WasifMatic/exception-dotnet-sdk/tree/1.0.0/doc/unix-date-time-converter.md)

