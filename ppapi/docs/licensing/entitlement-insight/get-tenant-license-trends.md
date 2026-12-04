---
title: Entitlement Insight - Get Tenant License Trends - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Get the license trends for the tenant for the specified entitlement. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/licensing/entitlement-insight/get-tenant-license-trends
platformId: efa9381a-e581-7f5e-2629-4ae4230e1dbf
---

# Entitlement Insight - Get Tenant License Trends

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Get the license trends for the tenant for the specified entitlement.

```http
GET https://api.powerplatform.com/licensing/entitlements/{entitlementId}/licenses?fromDate={fromDate}&toDate={toDate}&api-version=2024-10-01
```

 With optional parameters: 

```http
GET https://api.powerplatform.com/licensing/entitlements/{entitlementId}/licenses?fromDate={fromDate}&toDate={toDate}&$top={$top}&$filter={$filter}&api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| entitlementId | path | True | string | The entitlement ID. |
| api-version | query | True | string | The API version. |
| fromDate | query | True | string | The start date (inclusive) of the query range. |
| toDate | query | True | string | The end date (inclusive) of the query range. |
| $filter | query |  | string | OData filter expression. |
| $top | query |  | integer (int32) | The maximum number of records to return. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | TenantEntitlementLicenseTrendResponseModelPagedResponse | Success |
| 204 No Content |  | No Content |
| 400 Bad Request |  | Bad Request |
| 401 Unauthorized |  | Unauthorized |
| 403 Forbidden |  | Forbidden |
| 404 Not Found |  | Not Found |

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
| LicenseModelType | The license model type. |
| LicenseTier | The tier of a license. |
| TenantEntitlementLicenseModel |  |
| TenantEntitlementLicenseTrendResponseModel |  |
| TenantEntitlementLicenseTrendResponseModelPagedResponse | A paged response with a continuation token. |

### LicenseModelType

Enumeration

The license model type.

| Value | Description |
| --- | --- |
| NotSpecified |  |
| Usl |  |
| Capacity |  |
| PayGo |  |
| TenantLicense |  |

### LicenseTier

Enumeration

The tier of a license.

| Value | Description |
| --- | --- |
| NotSpecified |  |
| Paid |  |
| Trial |  |
| Internal |  |

### TenantEntitlementLicenseModel

Object

| Name | Type | Description |
| --- | --- | --- |
| entitled | number (double) |  |
| licenseId | string |  |
| licenseQuantity | integer (int32) |  |
| licenseStatus | string |  |
| licenseTier | LicenseTier | The tier of a license. |
| productName | string |  |
| skuId | string |  |

### TenantEntitlementLicenseTrendResponseModel

Object

| Name | Type | Description |
| --- | --- | --- |
| date | string (date-time) |  |
| licenseModelType | LicenseModelType | The license model type. |
| licenses | TenantEntitlementLicenseModel[] |  |

### TenantEntitlementLicenseTrendResponseModelPagedResponse

Object

A paged response with a continuation token.

| Name | Type | Description |
| --- | --- | --- |
| @odata.count | integer (int32) |  |
| @odata.nextLink | string |  |
| continuationtoken | string |  |
| value | TenantEntitlementLicenseTrendResponseModel[] |  |