---
title: Users - Apply Admin Role - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Apply the system administrator role to the selected user. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/usermanagement/users/apply-admin-role
platformId: 1f9bb475-bbac-aacd-fc75-f29a437d34bf
---

# Users - Apply Admin Role

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Apply the system administrator role to the selected user.

```http
POST https://api.powerplatform.com/usermanagement/environments/{environmentId}/user/applyAdminRole?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| environmentId | path | True | string | The environment ID. |
| api-version | query | True | string | The API version. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK |  | Success |

## Security

### oauth2

Microsoft Entra ID OAuth2

Type:  oauth2Flow:  implicitAuthorization URL:  https://login.microsoftonline.com/common/oauth2/authorize?resource=https://api.powerplatform.com

#### Scopes

| Name | Description |
| --- | --- |
| .default | .default |