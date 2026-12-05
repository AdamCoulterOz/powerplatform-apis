---
title: Role Based Access Control - List Role Definitions - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - List role definitions. Retrieves a list of role definitions. Preview. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/authorization/role-based-access-control/list-role-definitions
platformId: fae97e9c-6ae4-de72-3e5a-cb1981f6433b
---

# Role Based Access Control - List Role Definitions

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

List role definitions. Retrieves a list of role definitions. Preview.

```http
GET https://api.powerplatform.com/authorization/roleDefinitions?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| api-version | query | True | string | The API version. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | RoleDefinitionResponse | A list of role definitions. |
| 400 Bad Request |  | Bad Request - The query parameters are invalid. |
| 401 Unauthorized |  | Unauthorized - Invalid credentials or missing authentication. |
| 404 Not Found |  | Not Found - The specified resource does not exist. |
| 500 Internal Server Error |  | Internal Server Error - Unexpected server error. |

## Security

### oauth2

Microsoft Entra ID OAuth2

Type:  oauth2Flow:  implicitAuthorization URL:  https://login.microsoftonline.com/common/oauth2/authorize?resource=https://api.powerplatform.com

#### Scopes

| Name | Description |
| --- | --- |
| .default | .default |

## Definitions

| Name | Description |
| --- | --- |
| RoleDefinitionResponse | The available role definitions for assignment. |
| Value |  |

### RoleDefinitionResponse

Object

The available role definitions for assignment.

| Name | Type | Description |
| --- | --- | --- |
| value | Value[] |  |

### Value

Object

| Name | Type | Description |
| --- | --- | --- |
| permissions | string[] |  |
| roleDefinitionId | string | Role definition ID |
| roleDefinitionName | string | Role definition name |