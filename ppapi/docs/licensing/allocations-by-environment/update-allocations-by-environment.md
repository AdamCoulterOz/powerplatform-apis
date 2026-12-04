---
title: Allocations By Environment - Update Allocations By Environment - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Update currency allocations and enforcement rules for an environment. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/licensing/allocations-by-environment/update-allocations-by-environment
platformId: a7c0520b-8129-e844-bec5-7f3729a91946
---

# Allocations By Environment - Update Allocations By Environment

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Update currency allocations and enforcement rules for an environment.

```http
PATCH https://api.powerplatform.com/licensing/allocationsByEnvironment?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| api-version | query | True | string | The API version. |

## Request Body

| Name | Type | Description |
| --- | --- | --- |
| currencyAllocations | CurrencyAllocationModel[] | The per-currency allocations, including enforcement rules such as TenantPool that can be enabled or disabled. |
| environmentId | string | The environment ID. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | AllocationByEnvironmentModel | Success |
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
| AllocationByEnvironmentModel | The currency allocations and enforcement rules for an environment. |
| CurrencyAllocationModel |  |
| EnforcementRule |  |
| EnforcementRuleTypes |  |
| ExternalCurrencyType | The available currency type that can be allocated to an environment. |

### AllocationByEnvironmentModel

Object

The currency allocations and enforcement rules for an environment.

| Name | Type | Description |
| --- | --- | --- |
| currencyAllocations | CurrencyAllocationModel[] | The per-currency allocations, including enforcement rules such as TenantPool that can be enabled or disabled. |
| environmentId | string | The environment ID. |

### CurrencyAllocationModel

Object

| Name | Type | Description |
| --- | --- | --- |
| allocated | integer (int32) |  |
| autoAllocated | number (double) |  |
| currencyType | ExternalCurrencyType | The available currency type that can be allocated to an environment. |
| enforcementRules | EnforcementRule[] |  |

### EnforcementRule

Object

| Name | Type | Description |
| --- | --- | --- |
| enabled | boolean |  |
| ruleType | EnforcementRuleTypes |  |

### EnforcementRuleTypes

Enumeration

| Value | Description |
| --- | --- |
| Alert |  |
| PayGo |  |
| TenantPool |  |
| Deny |  |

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