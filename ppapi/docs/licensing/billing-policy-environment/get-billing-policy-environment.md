---
title: Billing Policy Environment - Get Billing Policy Environment - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Get the environment linked to the billing policy. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/licensing/billing-policy-environment/get-billing-policy-environment
platformId: 109ec183-1117-9371-9b0f-d11cb631980c
---

# Billing Policy Environment - Get Billing Policy Environment

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Get the environment linked to the billing policy.

```http
GET https://api.powerplatform.com/licensing/billingPolicies/{billingPolicyId}/environments/{environmentId}?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| billingPolicyId | path | True | string | The billing policy ID. |
| environmentId | path | True | string | The environment ID. |
| api-version | query | True | string | The API version. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | BillingPolicyEnvironmentResponseModelV1 | Success |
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

### BillingPolicyEnvironmentResponseModelV1

Object

| Name | Type | Description |
| --- | --- | --- |
| billingPolicyId | string |  |
| environmentId | string |  |