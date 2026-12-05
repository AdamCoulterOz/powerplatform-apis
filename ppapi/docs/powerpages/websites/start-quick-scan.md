---
title: Websites - Start Quick Scan - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Execute quick scan for a Power Pages website. Execute a quick scan for a Power Pages website. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/powerpages/websites/start-quick-scan
platformId: 5a4df591-5e96-53fa-7282-3f4741f07711
---

# Websites - Start Quick Scan

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Execute quick scan for a Power Pages website. Execute a quick scan for a Power Pages website.

```http
POST https://api.powerplatform.com/powerpages/environments/{environmentId}/websites/{id}/scan/quick/execute?api-version=2024-10-01
```

 With optional parameters: 

```http
POST https://api.powerplatform.com/powerpages/environments/{environmentId}/websites/{id}/scan/quick/execute?lcid={lcid}&api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| environmentId | path | True | string | The environment ID. |
| id | path | True | string | Website unique identifier (ID). |
| api-version | query | True | string | The API version. |
| lcid | query |  | string | Language code identifier (LCID) for the website. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | PortalScanIssues[] | Success |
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
| PortalScanIssues |  |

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

### PortalScanIssues

Object

| Name | Type | Description |
| --- | --- | --- |
| category | enum:<br>- Configuration Issues<br>- Performance<br>- Portal Startup Issue<br>- Provisioning issues<br>- Security | The category of the issue |
| description | string | Detailed description of the issue |
| issue | string | The specific issue identified |
| learnMoreUrl | string (uri) | URL for more information about the issue |
| result | enum:<br>- Error<br>- Pass<br>- Warning | The result of the issue check |