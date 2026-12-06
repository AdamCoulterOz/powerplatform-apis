---
title: Websites - Convert Trial To Production - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Convert a trial Power Pages website to production. Convert a trial website to a production website. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/powerpages/websites/convert-trial-to-production
platformId: 5c2fcae9-c59d-561a-437b-afa747c30524
---

# Websites - Convert Trial To Production

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Convert a trial Power Pages website to production. Convert a trial website to a production website.

```http
POST https://api.powerplatform.com/powerpages/environments/{environmentId}/websites/{id}/convertToProduction?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| environmentId | path | True | string | The environment ID. |
| id | path | True | string | Website unique identifier (ID). |
| api-version | query | True | string | The API version. |

## Request Body

| Name | Type | Description |
| --- | --- | --- |
| EnableCDN | boolean | Enable Content Delivery Network (CDN) for the website |
| EnableWAF | boolean | Enable Web Application Firewall (WAF) for the website |
| UseDynamics365PortalAddOnLicense | boolean | Use Dynamics 365 Portal Add-On License for the website |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 202 Accepted |  | Accepted<br><br>Headers<br><br>Operation-Location: string |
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
| ConvertTrialToProductionRequest |  |
| Details |  |
| Error |  |
| ErrorMessage |  |

### ConvertTrialToProductionRequest

Object

| Name | Type | Default value | Description |
| --- | --- | --- | --- |
| EnableCDN | boolean | False | Enable Content Delivery Network (CDN) for the website |
| EnableWAF | boolean | False | Enable Web Application Firewall (WAF) for the website |
| UseDynamics365PortalAddOnLicense | boolean | False | Use Dynamics 365 Portal Add-On License for the website |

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