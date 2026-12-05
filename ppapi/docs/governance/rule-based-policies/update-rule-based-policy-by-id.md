---
title: Rule Based Policies - Update Rule Based Policy By ID - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Update a rule-based policy by ID. Updates a policy by ID including rule sets and metadata. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/governance/rule-based-policies/update-rule-based-policy-by-id
platformId: c9a5aa30-ec8a-28c0-8aa7-997d8cd51584
---

# Rule Based Policies - Update Rule Based Policy By ID

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Update a rule-based policy by ID. Updates a policy by ID including rule sets and metadata.

```http
PUT https://api.powerplatform.com/governance/ruleBasedPolicies/{policyId}?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| policyId | path | True | string | The unique identifier of the policy. |
| api-version | query | True | string | The API version. |

## Request Body

| Name | Type | Description |
| --- | --- | --- |
| name | string | The name of the policy. |
| ruleSets | RuleSet[] |  |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | RuleAssignment | The details of the policy. |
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
| PolicyRequest |  |
| RuleAssignment |  |
| RuleSet |  |

### PolicyRequest

Object

| Name | Type | Description |
| --- | --- | --- |
| name | string | The name of the policy. |
| ruleSets | RuleSet[] |  |

### RuleAssignment

Object

| Name | Type | Description |
| --- | --- | --- |
| policyId | string | The unique identifier of the policy. |
| resourceId | string | The unique identifier of the resource. |
| resourceType | enum:<br>- Environment<br>- EnvironmentGroup<br>- NotSpecified | The type of resource assigned to the rule. |
| ruleSetCount | integer | The count of rule sets assigned. |
| tenantId | string | The unique identifier of the tenant. |

### RuleSet

Object

| Name | Type | Description |
| --- | --- | --- |
| id | string | The unique identifier of the rule set. |
| inputs | object | The inputs for the rule set, which may vary based on the rule. |
| version | string | The version of the rule set. |