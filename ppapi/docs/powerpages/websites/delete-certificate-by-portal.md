---
title: Websites - Delete Certificate By Portal - REST API (Power Platform API) | Microsoft Learn
description: 'Delete a certificate associated with a website. Deletes the certificate identified by the given thumbprint and type from the website. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/powerpages/websites/delete-certificate-by-portal
platformId: 281dcf92-3761-33f3-52b5-a6980ce8b0ca
---

# Websites - Delete Certificate By Portal

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Delete a certificate associated with a website. Deletes the certificate identified by the given thumbprint and type from the website.

```http
DELETE https://api.powerplatform.com/powerpages/environments/{environmentId}/websites/{id}/certificates?thumbprint={thumbprint}&certType={certType}&api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| environmentId | path | True | string | The environment ID. |
| id | path | True | string | Website unique identifier (ID). |
| api-version | query | True | string | The API version. |
| certType | query | True | string | The type of certificate (e.g., SSL, MANAGED). |
| thumbprint | query | True | string | The thumbprint of the certificate to delete. |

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