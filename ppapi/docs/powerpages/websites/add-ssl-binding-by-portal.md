---
title: Websites - Add Ssl Binding By Portal - REST API (Power Platform API) | Microsoft Learn
description: 'Add an SSL binding to a website. Binds the specified certificate thumbprint to the custom domain hostname of the website. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/powerpages/websites/add-ssl-binding-by-portal
platformId: f887c053-56bf-1e2c-e53b-8e6063c0a976
---

# Websites - Add Ssl Binding By Portal

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Add an SSL binding to a website. Binds the specified certificate thumbprint to the custom domain hostname of the website.

```http
POST https://api.powerplatform.com/powerpages/environments/{environmentId}/websites/{id}/sslBindings?thumbprint={thumbprint}&hostName={hostName}&api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| environmentId | path | True | string | The environment ID. |
| id | path | True | string | Website unique identifier (ID). |
| api-version | query | True | string | The API version. |
| hostName | query | True | string | The custom domain hostname to bind the certificate to. |
| thumbprint | query | True | string | The thumbprint of the certificate to bind. |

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