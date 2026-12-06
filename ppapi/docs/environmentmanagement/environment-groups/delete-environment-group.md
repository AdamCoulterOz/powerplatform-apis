---
title: Environment Groups - Delete Environment Group - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Delete the environment group. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/environmentmanagement/environment-groups/delete-environment-group
platformId: 1fa36c30-00f2-881c-71b8-58d8736e1318
---

# Environment Groups - Delete Environment Group

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Delete the environment group.

```http
DELETE https://api.powerplatform.com/environmentmanagement/environmentGroups/{groupId}?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| groupId | path | True | string | The group ID. |
| api-version | query | True | string | The API version. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK |  | Success |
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
| extensions | api.powerplatform.com.power-platform.environmentmanagement.environmentgroups.deleteenvironmentgroup |  |
| instance | string |  |
| status | integer (int32) |  |
| title | string |  |
| type | string |  |