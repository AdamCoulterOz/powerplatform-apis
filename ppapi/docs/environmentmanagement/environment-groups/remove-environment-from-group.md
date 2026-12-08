---
title: Environment Groups - Remove Environment From Group - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Remove the environment from the environment group. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/environmentmanagement/environment-groups/remove-environment-from-group
platformId: 580ddadb-26e0-6a6f-405e-f9ec5af4c180
---

# Environment Groups - Remove Environment From Group

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Remove the environment from the environment group.

```http
POST https://api.powerplatform.com/environmentmanagement/environmentGroups/{groupId}/removeEnvironment/{environmentId}?api-version=2024-10-01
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
| extensions | api.powerplatform.com.power-platform.environmentmanagement.environmentgroups.removeenvironmentfromgroup |  |
| instance | string |  |
| status | integer (int32) |  |
| title | string |  |
| type | string |  |