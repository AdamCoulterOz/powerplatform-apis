---
title: Rule Based Policies - Create Enviornment Group Rule Based Assignment - REST API (Power Platform API) | Microsoft Learn
description: 'Create an environment group rule-based assignment. Creates a rule-based policy assignment for an environment group. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/governance/rule-based-policies/create-enviornment-group-rule-based-assignment
platformId: a7c73c7c-3c5b-0b0c-fbf0-fa781924dd93
---

# Rule Based Policies - Create Enviornment Group Rule Based Assignment

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Create an environment group rule-based assignment. Creates a rule-based policy assignment for an environment group.

```http
POST https://api.powerplatform.com/governance/ruleBasedPolicies/{policyId}/environmentGroups/{groupId}/assignments?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| groupId | path | True | string | The unique identifier of the environment group. |
| policyId | path | True | string | The unique identifier of the policy. |
| api-version | query | True | string | The API version. |

## Request Body

| Name | Type | Description |
| --- | --- | --- |
| assignmentOverrides | PolicyAssignmentOverride[] | List of policy assignment overrides. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | RuleAssignment | The details of the policy. |
| 201 Created | RuleAssignment | Record created. |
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
| PolicyAssignmentOverride |  |
| PolicyAssignmentRequest |  |
| RuleAssignment |  |

### PolicyAssignmentOverride

Object

| Name | Type | Description |
| --- | --- | --- |
| behaviorType | enum:<br>- Exclude<br>- Include<br>- NotSpecified | The Behavior type. |
| resourceId | string | Resource ID, for example, the environment group ID. |
| resourceType | enum:<br>- Environment<br>- EnvironmentGroup<br>- NotSpecified<br>- Tenant | The Resource type. |

### PolicyAssignmentRequest

Object

| Name | Type | Description |
| --- | --- | --- |
| assignmentOverrides | PolicyAssignmentOverride[] | List of policy assignment overrides. |

### RuleAssignment

Object

| Name | Type | Description |
| --- | --- | --- |
| policyId | string | The unique identifier of the policy. |
| resourceId | string | The unique identifier of the resource. |
| resourceType | enum:<br>- Environment<br>- EnvironmentGroup<br>- NotSpecified | The type of resource assigned to the rule. |
| ruleSetCount | integer | The count of rule sets assigned. |
| tenantId | string | The unique identifier of the tenant. |