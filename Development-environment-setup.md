# How to setup development environment

## Install PostgreSql

## Create local user secret

1. Open solution with Visual Studio 2022
2. Right click `SprmApi` project and click `Manage user secret`
3. Paste below json and save(and replace all the value)

```json
{
  "ApiSettings": {
    "ConnectionString": "Your database connection string",
    "SignKey": "Any string",
    "DefaultAdmin": "The admin count username",
    "DefaultPassword": "Admin account password",
    "JwtSettings": {
      "Issuer": "Your JWT token issuer",
      "SignKey": "JWT token secret"
    }
  }
}
```