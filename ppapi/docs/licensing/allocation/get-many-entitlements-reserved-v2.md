---
title: Allocation - Get Many Entitlements Reserved V2 - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Get the reserved entitlements for the scope. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/licensing/allocation/get-many-entitlements-reserved-v2
platformId: 52e88fe2-704b-0953-4410-5cb8d28e75ab
---

# Allocation - Get Many Entitlements Reserved V2

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Get the reserved entitlements for the scope.

```http
GET https://api.powerplatform.com/licensing/allocationsV2/entitlements/reserved?api-version=2024-10-01
```

 With optional parameters: 

```http
GET https://api.powerplatform.com/licensing/allocationsV2/entitlements/reserved?$filter={$filter}&api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| api-version | query | True | string | The API version. |
| $filter | query |  | string | OData filter expression. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | EntitlementReservedResponseModel[] | Success |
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
| EntitlementReservedResponseModel | The reserved allocation for an entitlement within a scope. |
| EntitlementUnit | The unit of measure for an entitlement. |
| ReservedModel | The reserved quantity and unit for an entitlement. |

### EntitlementReservedResponseModel

Object

The reserved allocation for an entitlement within a scope.

| Name | Type | Description |
| --- | --- | --- |
| entitlementId | string |  |
| reserved | ReservedModel | The reserved quantity and unit for an entitlement. |

### EntitlementUnit

Enumeration

The unit of measure for an entitlement.

| Value | Description |
| --- | --- |
| NotSpecified |  |
| MB |  |
| Count |  |
| Hour |  |

### ReservedModel

Object

The reserved quantity and unit for an entitlement.

| Name | Type | Description |
| --- | --- | --- |
| quantity | number (double) |  |
| unit | EntitlementUnit | The unit of measure for an entitlement. |