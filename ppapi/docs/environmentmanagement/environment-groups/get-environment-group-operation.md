---
title: Environment Groups - Get Environment Group Operation - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Get operation status. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/environmentmanagement/environment-groups/get-environment-group-operation
platformId: ed54efef-95dc-416e-99ad-81c8c3a61d6a
---

# Environment Groups - Get Environment Group Operation

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Get operation status.

```http
GET https://api.powerplatform.com/environmentmanagement/environmentGroupOperations/{operationId}?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| operationId | path | True | string (uuid) | The operation ID. |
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
| extensions | api.powerplatform.com.power-platform.environmentmanagement.environmentgroups.getenvironmentgroupoperation |  |
| instance | string |  |
| status | integer (int32) |  |
| title | string |  |
| type | string |  |