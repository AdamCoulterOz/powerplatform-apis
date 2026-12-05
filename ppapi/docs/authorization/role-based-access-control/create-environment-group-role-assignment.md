---
title: Role Based Access Control - Create Environment Group Role Assignment - REST API (Power Platform API) | Microsoft Learn
description: 'Create environment group role assignment. Creates a new role assignment for the specified environment group. Preview. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/authorization/role-based-access-control/create-environment-group-role-assignment
platformId: 17a5a485-b004-4daa-fca8-8124e1825e7f
---

# Role Based Access Control - Create Environment Group Role Assignment

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Create environment group role assignment. Creates a new role assignment for the specified environment group. Preview.

```http
POST https://api.powerplatform.com/authorization/environmentGroups/{environmentGroupId}/roleAssignments?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| environmentGroupId | path | True | string | The unique identifier of the environment group. |
| api-version | query | True | string | The API version. |

## Request Body

| Name | Type | Description |
| --- | --- | --- |
| principalObjectId | string | The ID of the principal to assign |
| principalType | string | The type of the principal |
| roleDefinitionId | string | The ID of the role definition |
| scope | string | The assignment scope |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 201 Created | RoleAssignmentResponse | Role assignment created. |
| 400 Bad Request |  | Bad Request - The body is invalid. |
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
| RoleAssignmentRequest | Request to assign a role to a principal. |
| RoleAssignmentResponse | The role assignments. |
| Value |  |

### RoleAssignmentRequest

Object

Request to assign a role to a principal.

| Name | Type | Description |
| --- | --- | --- |
| principalObjectId | string | The ID of the principal to assign |
| principalType | string | The type of the principal |
| roleDefinitionId | string | The ID of the role definition |
| scope | string | The assignment scope |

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