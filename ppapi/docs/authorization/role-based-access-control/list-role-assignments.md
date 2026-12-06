---
title: Role Based Access Control - List Role Assignments - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - List role assignments. Retrieves a list of role assignments. Preview. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/authorization/role-based-access-control/list-role-assignments
platformId: 33c1303f-a2ce-a8aa-3475-16072f24af63
---

# Role Based Access Control - List Role Assignments

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

List role assignments. Retrieves a list of role assignments. Preview.

```http
GET https://api.powerplatform.com/authorization/roleAssignments?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| api-version | query | True | string | The API version. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | RoleAssignmentResponse | A list of role assignments. |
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
| RoleAssignmentResponse | The role assignments. |
| Value |  |

### RoleAssignmentResponse

Object

The role assignments.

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