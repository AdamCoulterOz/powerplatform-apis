---
title: Rule Based Policies - List Rule Assignments By Environment Id - REST API (Power Platform API) | Microsoft Learn
description: 'List rule-based policy assignments for a specific environment. Lists rule assignments for a specific environment. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/governance/rule-based-policies/list-rule-assignments-by-environment-id
platformId: 695f4699-a959-d52a-e1d1-4eccb99b563f
---

# Rule Based Policies - List Rule Assignments By Environment Id

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

List rule-based policy assignments for a specific environment. Lists rule assignments for a specific environment.

```http
GET https://api.powerplatform.com/governance/ruleBasedPolicies/environments/{environmentId}/assignments?includeRuleSetCounts={includeRuleSetCounts}&api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| environmentId | path | True | string | The unique identifier of the environment group. |
| api-version | query | True | string | The API version. |
| includeRuleSetCounts | query | True | boolean | Flag to include rule set counts in the response. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | RuleAssignmentsResponse | A list of policy assignments for the specified policy. |
| 400 Bad Request |  | Bad Request - The query parameters are invalid. |
| 401 Unauthorized |  | Unauthorized - Invalid credentials or missing authentication. |
| 404 Not Found |  | Not Found - The specified policy does not exist. |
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
| RuleAssignment |  |
| RuleAssignmentsResponse |  |

### RuleAssignment

Object

| Name | Type | Description |
| --- | --- | --- |
| policyId | string | The unique identifier of the policy. |
| resourceId | string | The unique identifier of the resource. |
| resourceType | enum:<br>- Environment<br>- EnvironmentGroup<br>- NotSpecified | The type of resource assigned to the rule. |
| ruleSetCount | integer | The count of rule sets assigned. |
| tenantId | string | The unique identifier of the tenant. |

### RuleAssignmentsResponse

Object

| Name | Type | Description |
| --- | --- | --- |
| value | RuleAssignment[] |  |