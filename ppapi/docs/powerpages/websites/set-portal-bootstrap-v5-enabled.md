---
title: Websites - Set Portal Bootstrap V5 Enabled - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Stamp bootstrap version five (5) status as enabled for website. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/powerpages/websites/set-portal-bootstrap-v5-enabled
platformId: dd9aaed0-98c6-31b4-5689-96087076730d
---

# Websites - Set Portal Bootstrap V5 Enabled

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Stamp bootstrap version five (5) status as enabled for website.

```http
PATCH https://api.powerplatform.com/powerpages/environments/{environmentId}/websites/{id}/SetPortalBootstrapV5Enabled?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| environmentId | path | True | string | The environment ID. |
| id | path | True | string | Website unique identifier (ID). |
| api-version | query | True | string | The API version. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK |  | Success |
| 400 Bad Request | ErrorMessage | Bad Request |
| 401 Unauthorized | ErrorMessage | Unauthorized |
| 404 Not Found | ErrorMessage | Not Found |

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
| Details |  |
| Error |  |
| ErrorMessage |  |

### Details

Object

| Name | Type | Description |
| --- | --- | --- |
| code | string | Error code |
| message | string | Error message |
| target | string | Target parameter |

### Error

Object

| Name | Type | Description |
| --- | --- | --- |
| code | string | Error code |
| details | Details[] |  |
| message | string | Error message |
| target | string | Target parameter |

### ErrorMessage

Object

| Name | Type | Description |
| --- | --- | --- |
| error | Error |  |