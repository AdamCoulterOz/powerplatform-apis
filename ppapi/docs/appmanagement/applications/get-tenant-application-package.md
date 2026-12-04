---
title: Applications - Get Tenant Application Package - REST API (Power Platform API) | Microsoft Learn
description: 'List the installable application packages for a tenant. Get the list of available application packages for a tenant. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/appmanagement/applications/get-tenant-application-package
platformId: 162cfa02-e2a4-ecb7-b11e-269ca815b412
---

# Applications - Get Tenant Application Package

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

List the installable application packages for a tenant. Get the list of available application packages for a tenant.

```http
GET https://api.powerplatform.com/appmanagement/applicationPackages?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| api-version | query | True | string | The API version. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | TenantApplicationPackageContinuationResponse | Success |
| 400 Bad Request |  | Bad Request |
| 401 Unauthorized |  | Unauthorized |
| 403 Forbidden |  | Forbidden |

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
| ApplicationVisibility | Application visibility |
| CatalogVisibility | Catalog visibility for the application |
| ErrorDetails |  |
| TenantApplicationPackage |  |
| TenantApplicationPackageContinuationResponse |  |

### ApplicationVisibility

Enumeration

Application visibility

| Value | Description |
| --- | --- |
| None |  |
| CrmAdminCenter |  |
| BapAdminCenter |  |
| OneAdminCenter |  |
| All |  |

### CatalogVisibility

Enumeration

Catalog visibility for the application

| Value | Description |
| --- | --- |
| None |  |
| AdminCenter |  |
| Teams |  |
| All |  |

### ErrorDetails

Object

| Name | Type | Description |
| --- | --- | --- |
| errorCode | integer (int32) | Error code from Dataverse |
| errorName | string | Error name |
| message | string | Error message |
| source | string | Source of the error |
| statusCode | integer (int32) | Status code for error |
| type | string | Error type |

### TenantApplicationPackage

Object

| Name | Type | Description |
| --- | --- | --- |
| applicationDescription | string | Application description |
| applicationId | string (uuid) | Application ID |
| applicationName | string | Application name |
| applicationVisibility | ApplicationVisibility | Application visibility |
| catalogVisibility | CatalogVisibility | Catalog visibility for the application |
| lastError | ErrorDetails |  |
| learnMoreUrl | string | Learn more URL |
| localizedDescription | string | Localized description of the tenant application package |
| localizedName | string | Localized name |
| publisherId | string (uuid) | Publisher ID |
| publisherName | string | Publisher name |
| uniqueName | string | Unique name of the tenant application package |

### TenantApplicationPackageContinuationResponse

Object

| Name | Type | Description |
| --- | --- | --- |
| @odata.nextLink | string |  |
| value | TenantApplicationPackage[] |  |