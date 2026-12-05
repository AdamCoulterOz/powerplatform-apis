---
title: Websites - Delete Ssl Binding By Thumbprint - REST API (Power Platform API) | Microsoft Learn
description: 'Delete SSL binding for a website by certificate thumbprint. Removes the SSL binding for the specified hostname and certificate thumbprint from the website. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/powerpages/websites/delete-ssl-binding-by-thumbprint
platformId: 7d9e3e86-e322-5c0f-5a38-450c3684ce47
---

# Websites - Delete Ssl Binding By Thumbprint

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Delete SSL binding for a website by certificate thumbprint. Removes the SSL binding for the specified hostname and certificate thumbprint from the website.

```http
DELETE https://api.powerplatform.com/powerpages/environments/{environmentId}/websites/{id}/sslBindings?hostName={hostName}&thumbprint={thumbprint}&api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| environmentId | path | True | string | The environment ID. |
| id | path | True | string | Website unique identifier (ID). |
| api-version | query | True | string | The API version. |
| hostName | query | True | string | The custom domain hostname whose SSL binding will be removed. |
| thumbprint | query | True | string | The thumbprint of the certificate to unbind. |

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