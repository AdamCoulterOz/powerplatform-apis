---
title: Currency Allocation - Get Currency Allocation By Environment - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Get currency allocations for the environment. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/licensing/currency-allocation/get-currency-allocation-by-environment
platformId: 608b3feb-b070-8b0e-f3da-ad626c67ac88
---

# Currency Allocation - Get Currency Allocation By Environment

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Get currency allocations for the environment.

```http
GET https://api.powerplatform.com/licensing/environments/{environmentId}/allocations?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| environmentId | path | True | string | The environment ID. |
| api-version | query | True | string | The API version. |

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
| AllocationsByEnvironmentResponseModelV1 | The response body includes environment ID and allocated currencies. |
| CurrencyAllocationResponseModelV1 |  |
| ExternalCurrencyType | The available currency type that can be allocated to an environment. |

### AllocationsByEnvironmentResponseModelV1

Object

The response body includes environment ID and allocated currencies.

| Name | Type | Description |
| --- | --- | --- |
| currencyAllocations | CurrencyAllocationResponseModelV1[] | The collection of currencies with allocation counts. |
| environmentId | string | The environment ID for which the currency has been allocated. |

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