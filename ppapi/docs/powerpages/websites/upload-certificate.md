---
title: Websites - Upload Certificate - REST API (Power Platform API) | Microsoft Learn
description: Upload a certificate for a website. Validates and uploads an SSL or managed certificate for the specified website.
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/powerpages/websites/upload-certificate
platformId: 142ebbc3-9602-bde7-d8ab-44e44acd9e36
---

# Websites - Upload Certificate

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Upload a certificate for a website. Validates and uploads an SSL or managed certificate for the specified website. The certificate file and password must be provided as multipart form data.

```http
POST https://api.powerplatform.com/powerpages/environments/{environmentId}/websites/{id}/certificates?certType={certType}&api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| file | formData |  | file | The certificate file (.pfx). |
| password | formData |  | string | The certificate password. |
| environmentId | path | True | string | The environment ID. |
| id | path | True | string | Website unique identifier (ID). |
| api-version | query | True | string | The API version. |
| certType | query | True | string | The type of certificate (e.g., SSL, MANAGED). |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | string | Success |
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