---
title: Currency Allocation - Patch Currency Allocation By Environment - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Allocate and deallocate the currencies for the environment. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/licensing/currency-allocation/patch-currency-allocation-by-environment
platformId: 4391d83a-18d3-7c7b-af81-e86d48cfc5f0
---

# Currency Allocation - Patch Currency Allocation By Environment

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Allocate and deallocate the currencies for the environment.

```http
PATCH https://api.powerplatform.com/licensing/environments/{environmentId}/allocations?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| environmentId | path | True | string | The environment ID. |
| api-version | query | True | string | The API version. |

## Request Body

| Name | Type | Description |
| --- | --- | --- |
| currencyAllocations | CurrencyAllocationRequestModelV1[] | Specify the request body with environment ID and currency details. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | AllocationsByEnvironmentResponseModelV1 | Success |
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
| AllocationsByEnvironmentPatchRequestModelV1 |  |
| AllocationsByEnvironmentResponseModelV1 | The response body includes environment ID and allocated currencies. |
| CurrencyAllocationRequestModelV1 |  |
| CurrencyAllocationResponseModelV1 |  |
| ExternalCurrencyType | The available currency type that can be allocated to an environment. |

### AllocationsByEnvironmentPatchRequestModelV1

Object

| Name | Type | Description |
| --- | --- | --- |
| currencyAllocations | CurrencyAllocationRequestModelV1[] | Specify the request body with environment ID and currency details. |

### AllocationsByEnvironmentResponseModelV1

Object

The response body includes environment ID and allocated currencies.

| Name | Type | Description |
| --- | --- | --- |
| currencyAllocations | CurrencyAllocationResponseModelV1[] | The collection of currencies with allocation counts. |
| environmentId | string | The environment ID for which the currency has been allocated. |

### CurrencyAllocationRequestModelV1

Object

| Name | Type | Description |
| --- | --- | --- |
| allocated | integer (int32) | Specify the currency count. |
| currencyType | ExternalCurrencyType | The available currency type that can be allocated to an environment. |

### CurrencyAllocationResponseModelV1

Object

| Name | Type | Description |
| --- | --- | --- |
| allocated | integer (int32) | The allocated count of currency type |
| currencyType | ExternalCurrencyType | The available currency type that can be allocated to an environment. |

### ExternalCurrencyType

Enumeration

The available currency type that can be allocated to an environment.

| Value | Description |
| --- | --- |
| AI |  |
| AppPass |  |
| AppPassForTeams |  |
| Invoice |  |
| MCSSessions |  |
| MCSMessages |  |
| PAHostedRPA |  |
| PAUnattendedRPA |  |
| PerFlowPlan |  |
| PortalAddOns |  |
| PortalLogins |  |
| PortalViews |  |
| PowerPagesAuthenticated |  |
| PowerPagesAnonymous |  |
| PowerAutomatePerProcess |  |
| ProcessMiningDataStorage |  |
| SCMessages |  |
| VAConversations |  |