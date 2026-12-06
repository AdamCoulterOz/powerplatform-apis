---
title: Environment Groups - Create Environment Group - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Create the environment group. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/environmentmanagement/environment-groups/create-environment-group
platformId: 52e97f50-08f4-fd12-aee3-314d96174533
---

# Environment Groups - Create Environment Group

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Create the environment group.

```http
POST https://api.powerplatform.com/environmentmanagement/environmentGroups?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| api-version | query | True | string | The API version. |

## Request Body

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
| extensions | api.powerplatform.com.power-platform.environmentmanagement.environmentgroups.createenvironmentgroup |  |
| instance | string |  |
| status | integer (int32) |  |
| title | string |  |
| type | string |  |