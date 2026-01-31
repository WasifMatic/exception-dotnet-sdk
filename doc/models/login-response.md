
# Login Response

*This model accepts additional fields of type object.*

## Structure

`LoginResponse`

## Fields

| Name | Type | Tags | Description |
|  --- | --- | --- | --- |
| `AccessToken` | `string` | Required | - |
| `ExpiresInSeconds` | `int` | Required | - |
| `RefreshToken` | `string` | Optional | Optional refresh token |
| `AdditionalProperties` | `object this[string key]` | Optional | - |

## Example (as JSON)

```json
{
  "accessToken": "accessToken6",
  "expiresInSeconds": 188,
  "refreshToken": "refreshToken6",
  "exampleAdditionalProperty": {
    "key1": "val1",
    "key2": "val2"
  }
}
```

