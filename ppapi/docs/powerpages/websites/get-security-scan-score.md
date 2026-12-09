---
title: Websites - Get Security Scan Score - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Get deep scan score for a Power Pages website. Get the deep scan score for a Power Pages website. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/powerpages/websites/get-security-scan-score
platformId: 0039bf01-4837-b338-8679-8a507fea7cad
---

# Websites - Get Security Scan Score

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Get deep scan score for a Power Pages website. Get the deep scan score for a Power Pages website.

```http
GET https://api.powerplatform.com/powerpages/environments/{environmentId}/websites/{id}/scan/deep/getSecurityScore?api-version=2024-10-01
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
| 200 OK | SiteSecurityScore | Success |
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
| SiteSecurityScore |  |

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

### SiteSecurityScore

Object

| Name | Type | Description |
| --- | --- | --- |
| succeededRules | integer | Number of rules that succeeded |
| totalRules | integer | Total number of rules |