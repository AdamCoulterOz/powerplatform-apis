---
title: Environment Groups - List Environment Groups - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - List the environment groups. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/environmentmanagement/environment-groups/list-environment-groups
platformId: 710ec088-45ab-8573-9a43-754fc19d059d
---

# Environment Groups - List Environment Groups

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

List the environment groups.

```http
GET https://api.powerplatform.com/environmentmanagement/environmentGroups?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| api-version | query | True | string | The API version. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | EnvironmentGroupResponseWithOdataContinuation | Success |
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
| EnvironmentGroupResponseWithOdataContinuation |  |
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

### EnvironmentGroupResponseWithOdataContinuation

Object

| Name | Type | Description |
| --- | --- | --- |
| @odata.nextLink | string |  |
| value | EnvironmentGroup[] |  |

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
| extensions | api.powerplatform.com.power-platform.environmentmanagement.environmentgroups.listenvironmentgroups |  |
| instance | string |  |
| status | integer (int32) |  |
| title | string |  |
| type | string |  |