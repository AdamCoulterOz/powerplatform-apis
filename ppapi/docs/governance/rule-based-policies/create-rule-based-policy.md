---
title: Rule Based Policies - Create Rule Based Policy - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Create a rule-based policy. Creates a rule-based policy with rule sets and metadata. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/governance/rule-based-policies/create-rule-based-policy
platformId: 5a847e3f-5bba-c384-8a7d-4686d761432b
---

# Rule Based Policies - Create Rule Based Policy

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Create a rule-based policy. Creates a rule-based policy with rule sets and metadata.

```http
POST https://api.powerplatform.com/governance/ruleBasedPolicies?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| api-version | query | True | string | The API version. |

## Request Body

| Name | Type | Description |
| --- | --- | --- |
| name | string | The name of the policy. |
| ruleSets | RuleSet[] |  |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | Policy | The details of the policy. |
| 400 Bad Request |  | Bad Request - The query parameters are invalid. |
| 401 Unauthorized |  | Unauthorized - Invalid credentials or missing authentication. |
| 404 Not Found |  | Not Found - The specified resource does not exist. |
| 500 Internal Server Error |  | Internal Server Error - Unexpected server error. |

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
| Policy |  |
| PolicyRequest |  |
| RuleSet |  |

### Policy

Object

| Name | Type | Description |
| --- | --- | --- |
| id | string | The unique identifier of the policy assignment. |
| lastModified | string (date-time) | The date and time when the policy was last modified. |
| name | string | The name of the policy. |
| ruleSetCount | integer | The number of rule sets associated with this policy. |
| ruleSets | RuleSet[] |  |
| tenantId | string | The unique identifier of the tenant. |

### PolicyRequest

Object

| Name | Type | Description |
| --- | --- | --- |
| name | string | The name of the policy. |
| ruleSets | RuleSet[] |  |

### RuleSet

Object

| Name | Type | Description |
| --- | --- | --- |
| id | string | The unique identifier of the rule set. |
| inputs | object | The inputs for the rule set, which may vary based on the rule. |
| version | string | The version of the rule set. |