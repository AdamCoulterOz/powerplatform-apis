---
title: Websites - Get Certificates By Portal - REST API (Power Platform API) | Microsoft Learn
description: 'Get certificates associated with a website. Returns the list of certificates associated with the specified website, filtered by certificate type. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/powerpages/websites/get-certificates-by-portal
platformId: 80f133c6-c17b-5c63-f833-35105f7b2fe5
---

# Websites - Get Certificates By Portal

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Get certificates associated with a website. Returns the list of certificates associated with the specified website, filtered by certificate type.

```http
GET https://api.powerplatform.com/powerpages/environments/{environmentId}/websites/{id}/certificates?certType={certType}&api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| environmentId | path | True | string | The environment ID. |
| id | path | True | string | Website unique identifier (ID). |
| api-version | query | True | string | The API version. |
| certType | query | True | string | The type of certificate to retrieve. Allowed values: SSL, MANAGED. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | CertificateDTO[] | Success |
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
| CertificateDTO |  |
| Details |  |
| Error |  |
| ErrorMessage |  |

### CertificateDTO

Object

| Name | Type | Description |
| --- | --- | --- |
| ExpirationDate | string (date-time) | The expiration date of the certificate. |
| Location | string | The Azure region where the certificate is stored. |
| SubjectName | string | The subject name of the certificate. |
| Thumbprint | string | The thumbprint of the certificate. |
| Type | string | The type of the certificate (e.g., SSL, MANAGED, AZURE\_MANAGED). |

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