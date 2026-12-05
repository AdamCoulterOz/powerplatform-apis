---
title: Websites - Update Site Visibility - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Update site visibility for a website. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/powerpages/websites/update-site-visibility
platformId: c593dcf3-8625-894f-3156-286b73960957
---

# Websites - Update Site Visibility

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Update site visibility for a website.

```http
POST https://api.powerplatform.com/powerpages/environments/{environmentId}/websites/{id}/updateSiteVisibility?api-version=2024-10-01
```

 With optional parameters: 

```http
POST https://api.powerplatform.com/powerpages/environments/{environmentId}/websites/{id}/updateSiteVisibility?siteVisibility={siteVisibility}&api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| environmentId | path | True | string | The environment ID. |
| id | path | True | string | Website unique identifier (ID). |
| api-version | query | True | string | The API version. |
| siteVisibility | query |  | string | Site visibility. |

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