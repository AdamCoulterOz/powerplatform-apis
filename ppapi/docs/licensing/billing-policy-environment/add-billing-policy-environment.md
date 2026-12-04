---
title: Billing Policy Environment - Add Billing Policy Environment - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Link billing policy ID with environments. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/licensing/billing-policy-environment/add-billing-policy-environment
platformId: 3002334a-5bec-f1e2-34b2-fe2996bff867
---

# Billing Policy Environment - Add Billing Policy Environment

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Link billing policy ID with environments.

```http
POST https://api.powerplatform.com/licensing/billingPolicies/{billingPolicyId}/environments/add?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| billingPolicyId | path | True | string | The billing policy ID. |
| api-version | query | True | string | The API version. |

## Request Body

| Name | Type | Description |
| --- | --- | --- |
| environmentIds | string[] |  |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK |  | Success |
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

### BillingPolicyEnvironmentAddRequestModel

Object

| Name | Type | Description |
| --- | --- | --- |
| environmentIds | string[] |  |