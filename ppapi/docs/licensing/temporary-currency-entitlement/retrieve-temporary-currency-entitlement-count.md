---
title: Temporary Currency Entitlement - Retrieve Temporary Currency Entitlement Count - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Get the temporary currency count and limit for the month by type. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/licensing/temporary-currency-entitlement/retrieve-temporary-currency-entitlement-count
platformId: 2ce25515-c688-ffb3-ad4d-99d3da164885
---

# Temporary Currency Entitlement - Retrieve Temporary Currency Entitlement Count

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Get the temporary currency count and limit for the month by type.

```http
POST https://api.powerplatform.com/licensing/TemporaryCurrencyEntitlement/{currencyType}/Count?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| currencyType | path | True | string | The currency type. |
| api-version | query | True | string | The API version. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | GetTemporaryCurrencyEntitlementCountResponseModel | Success |
| 400 Bad Request | NeptuneValidationError[] | Bad Request |
| 500 Internal Server Error |  | Internal Server Error |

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
| GetTemporaryCurrencyEntitlementCountResponseModel |  |
| IErrorDetail |  |
| NeptuneValidationError |  |
| NeptuneValidationErrorMessage |  |

### GetTemporaryCurrencyEntitlementCountResponseModel

Object

| Name | Type | Description |
| --- | --- | --- |
| entitledQuantity | integer (int64) |  |
| temporaryCurrencyEntitlementCount | integer (int32) |  |
| temporaryCurrencyEntitlementsAllowedPerMonth | integer (int32) |  |

### IErrorDetail

Object

| Name | Type | Description |
| --- | --- | --- |
| code | string |  |
| message | string |  |
| target | string |  |

### NeptuneValidationError

Object

| Name | Type | Description |
| --- | --- | --- |
| code | string |  |
| details | IErrorDetail[] |  |
| errorMessage | NeptuneValidationErrorMessage |  |
| key | string |  |
| message | string |  |
| target | string |  |

### NeptuneValidationErrorMessage

Object

| Name | Type | Description |
| --- | --- | --- |
| code | string |  |
| helpLink | string |  |
| message | string |  |
| operationCode | string |  |
| target | string |  |