---
title: Allocation - Put Allocations V2 - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Set the allocations for the scope. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/licensing/allocation/put-allocations-v2
platformId: fc29988b-3f15-949d-076a-ea6533a2eee7
---

# Allocation - Put Allocations V2

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Set the allocations for the scope.

```http
PUT https://api.powerplatform.com/licensing/allocationsV2?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| api-version | query | True | string | The API version. |

## Request Body

| Name | Type | Description |
| --- | --- | --- |
| allocatedEntitlements | EntitlementAllocationModel[] | Allocated entitlements. |
| scope | ScopeModel |  |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | NeptuneOperationResult | Success |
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
| AllocationEnforcementRule |  |
| AllocationEnforcementRuleTypes | The type of an allocation enforcement rule. |
| AllocationModel |  |
| AllocationPutRequestModel | Allocation data for a scope, used in allocation requests and operation results. |
| EntitlementAllocationModel |  |
| EntitlementUnit | The unit of measure for an entitlement. |
| NeptuneOperationResult | The result of a Neptune operation. |
| ScopeModel |  |

### AllocationEnforcementRule

Object

| Name | Type | Description |
| --- | --- | --- |
| enabled | boolean |  |
| ruleData | object | Optional rule-specific configuration data. |
| ruleType | AllocationEnforcementRuleTypes | The type of an allocation enforcement rule. |

### AllocationEnforcementRuleTypes

Enumeration

The type of an allocation enforcement rule.

| Value | Description |
| --- | --- |
| NotSpecified |  |
| Alert |  |
| PayGo |  |
| TenantPool |  |
| Deny |  |
| Throttle |  |

### AllocationModel

Object

| Name | Type | Description |
| --- | --- | --- |
| autoAllocated | number (double) |  |
| quantity | number (double) |  |
| unit | EntitlementUnit | The unit of measure for an entitlement. |

### AllocationPutRequestModel

Object

Allocation data for a scope, used in allocation requests and operation results.

| Name | Type | Description |
| --- | --- | --- |
| allocatedEntitlements | EntitlementAllocationModel[] | Allocated entitlements. |
| scope | ScopeModel |  |

### EntitlementAllocationModel

Object

| Name | Type | Description |
| --- | --- | --- |
| allocation | AllocationModel |  |
| enforcementRules | AllocationEnforcementRule[] |  |
| entitlementId | string |  |

### EntitlementUnit

Enumeration

The unit of measure for an entitlement.

| Value | Description |
| --- | --- |
| NotSpecified |  |
| MB |  |
| Count |  |
| Hour |  |

### NeptuneOperationResult

Object

The result of a Neptune operation.

| Name | Type | Description |
| --- | --- | --- |
| isErrorResult | boolean | Indicates whether the operation result represents an error. |
| statusCode | string | The symbolic HTTP status of the operation result, such as OK. |
| value | AllocationPutRequestModel | Allocation data for a scope, used in allocation requests and operation results. |

### ScopeModel

Object

| Name | Type | Description |
| --- | --- | --- |
| environmentGroupId | string |  |
| environmentId | string |  |
| resourceId | string |  |
| tenantId | string |  |
| userGroupId | string |  |
| userId | string |  |