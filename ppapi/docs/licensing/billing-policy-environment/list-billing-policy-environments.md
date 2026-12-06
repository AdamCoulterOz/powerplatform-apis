---
title: Billing Policy Environment - List Billing Policy Environments - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Get the list of environments linked to the billing policy. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/licensing/billing-policy-environment/list-billing-policy-environments
platformId: 885c81b8-8349-b4e5-55b5-fa5184aaeda0
---

# Billing Policy Environment - List Billing Policy Environments

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Get the list of environments linked to the billing policy.

```http
GET https://api.powerplatform.com/licensing/billingPolicies/{billingPolicyId}/environments?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| billingPolicyId | path | True | string | The billing policy ID. |
| api-version | query | True | string | The API version. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | BillingPolicyEnvironmentResponseModelV1ResponseWithOdataContinuation | Success |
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
| BillingPolicyEnvironmentResponseModelV1 |  |
| BillingPolicyEnvironmentResponseModelV1ResponseWithOdataContinuation |  |

### BillingPolicyEnvironmentResponseModelV1

Object

| Name | Type | Description |
| --- | --- | --- |
| billingPolicyId | string |  |
| environmentId | string |  |

### BillingPolicyEnvironmentResponseModelV1ResponseWithOdataContinuation

Object

| Name | Type | Description |
| --- | --- | --- |
| @odata.nextLink | string |  |
| value | BillingPolicyEnvironmentResponseModelV1[] |  |