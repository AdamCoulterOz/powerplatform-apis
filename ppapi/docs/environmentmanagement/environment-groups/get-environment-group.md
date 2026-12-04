---
title: Environment Groups - Get Environment Group - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Get the environment group. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/environmentmanagement/environment-groups/get-environment-group
platformId: 325ad407-2af8-dcad-cf6f-8ce0f2b35642
---

# Environment Groups - Get Environment Group

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Get the environment group.

```http
GET https://api.powerplatform.com/environmentmanagement/environmentGroups/{groupId}?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| groupId | path | True | string | The group ID. |
| api-version | query | True | string | The API version. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | EnvironmentGroup | Success |
| 204 No Content |  | No Content |
| 400 Bad Request | ProblemDetails | Bad Request |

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
| EnvironmentGroup |  |
| Principal |  |
| ProblemDetails |  |

### EnvironmentGroup

Object

| Name | Type | Description |
| --- | --- | --- |
| childrenGroupIds | string[] (uuid) |  |
| createdBy | Principal |  |
| createdTime | string (date-time) |  |
| description | string |  |
| displayName | string |  |
| id | string (uuid) |  |
| lastModifiedBy | Principal |  |
| lastModifiedTime | string (date-time) |  |
| parentGroupId | string (uuid) |  |

### Principal

Object

| Name | Type | Description |
| --- | --- | --- |
| displayName | string |  |
| email | string |  |
| id | string |  |
| tenantId | string |  |
| type | string |  |
| userPrincipalName | string |  |

### ProblemDetails

Object

| Name | Type | Description |
| --- | --- | --- |
| detail | string |  |
| extensions | api.powerplatform.com.power-platform.environmentmanagement.environmentgroups.getenvironmentgroup |  |
| instance | string |  |
| status | integer (int32) |  |
| title | string |  |
| type | string |  |