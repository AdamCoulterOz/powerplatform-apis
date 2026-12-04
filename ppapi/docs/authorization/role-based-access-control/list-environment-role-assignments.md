---
title: Role Based Access Control - List Environment Role Assignments - REST API (Power Platform API) | Microsoft Learn
description: 'List environment role assignments. Retrieves a list of role assignments for the specified environment. Preview. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/authorization/role-based-access-control/list-environment-role-assignments
platformId: b7b2bef3-d5fb-df05-c4ab-978b281900ad
---

# Role Based Access Control - List Environment Role Assignments

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

List environment role assignments. Retrieves a list of role assignments for the specified environment. Preview.

```http
GET https://api.powerplatform.com/authorization/environments/{environmentId}/roleAssignments?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| environmentId | path | True | string | The unique identifier of the environment. |
| api-version | query | True | string | The API version. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | RoleAssignmentResponse | A list of role assignments for the environment. |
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