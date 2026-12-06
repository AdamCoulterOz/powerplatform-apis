---
title: Currency Reports - List Currency Reports - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Get the currency report for the tenant. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/licensing/currency-reports/list-currency-reports
platformId: 59e722c6-8233-3478-37fa-8a51bba9f04e
---

# Currency Reports - List Currency Reports

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Get the currency report for the tenant.

```http
GET https://api.powerplatform.com/licensing/tenantCapacity/currencyReports?api-version=2024-10-01
```

 With optional parameters: 

```http
GET https://api.powerplatform.com/licensing/tenantCapacity/currencyReports?includeAllocations={includeAllocations}&includeConsumptions={includeConsumptions}&api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| api-version | query | True | string | The API version. |
| includeAllocations | query |  | boolean | Flag indicating whether to include allocations. |
| includeConsumptions | query |  | boolean | Flag indicating whether to include consumption data. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | CurrencyReportV2[] | Success |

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
| CurrencyConsumption |  |
| CurrencyReportV2 |  |
| ExternalCurrencyType | The available currency type that can be allocated to an environment. |

### CurrencyConsumption

Object

| Name | Type | Description |
| --- | --- | --- |
| lastUpdatedDay | string (date-time) |  |
| unitsConsumed | integer (int64) |  |

### CurrencyReportV2

Object

| Name | Type | Description |
| --- | --- | --- |
| allocated | integer (int64) |  |
| consumed | CurrencyConsumption |  |
| currencyType | ExternalCurrencyType | The available currency type that can be allocated to an environment. |
| purchased | integer (int64) |  |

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