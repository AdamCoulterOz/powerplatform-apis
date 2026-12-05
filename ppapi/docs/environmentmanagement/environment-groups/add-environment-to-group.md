---
title: Environment Groups - Add Environment To Group - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Add the environment to the environment group. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/environmentmanagement/environment-groups/add-environment-to-group
platformId: 64237b95-e7b0-c9ca-37eb-a5d2a18f0bf8
---

# Environment Groups - Add Environment To Group

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Add the environment to the environment group.

```http
POST https://api.powerplatform.com/environmentmanagement/environmentGroups/{groupId}/addEnvironment/{environmentId}?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| environmentId | path | True | string | The environment ID. |
| groupId | path | True | string (uuid) | The group ID. |
| api-version | query | True | string | The API version. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 202 Accepted |  | Accepted |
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

### ProblemDetails

Object

| Name | Type | Description |
| --- | --- | --- |
| detail | string |  |
| extensions | api.powerplatform.com.power-platform.environmentmanagement.environmentgroups.addenvironmenttogroup |  |
| instance | string |  |
| status | integer (int32) |  |
| title | string |  |
| type | string |  |