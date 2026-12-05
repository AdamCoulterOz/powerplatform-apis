---
title: Rule Sets - Get Rule Set List For Tenant - REST API (Power Platform API) | Microsoft Learn
description: 'List Rule Sets for Tenant. Returns all the Rule Sets under the given tenant with OData pagination support. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/governance/rule-sets/get-rule-set-list-for-tenant
platformId: 3b54636c-1fce-e14e-ed71-cfeedf7a90eb
---

# Rule Sets - Get Rule Set List For Tenant

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

List Rule Sets for Tenant. Returns all the Rule Sets under the given tenant with OData pagination support.

```http
GET https://api.powerplatform.com/governance/ruleSets?api-version=2024-10-01
```

 With optional parameters: 

```http
GET https://api.powerplatform.com/governance/ruleSets?$select={$select}&$filter={$filter}&$expand={$expand}&$skiptoken={$skiptoken}&$top={$top}&api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| api-version | query | True | string | The API version. |
| $expand | query |  | string | OData expand query option. |
| $filter | query |  | string | OData filter query option. |
| $select | query |  | string | OData select query option. |
| $skiptoken | query |  | string | OData skip token for pagination. |
| $top | query |  | integer | OData top query option to limit results. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | MgGovODataResponse | Successfully retrieved Rule Set list. |
| 400 Bad Request | MgGovErrorResponse | Bad Request. |
| 401 Unauthorized | MgGovErrorResponse | Unauthorized. |
| 403 Forbidden | MgGovErrorResponse | Forbidden. |
| 500 Internal Server Error | MgGovErrorResponse | Internal Server Error. |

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
| Error |  |
| MgGovEnvironmentValues | Environment information. |
| MgGovErrorResponse | Standard error response. |
| MgGovFilterType | The type of environment filter. |
| MgGovODataResponse | OData response wrapper with continuation support. |
| MgGovPolicyEnvironmentFilter | Defines the environment filters. |
| MgGovResourceType | The type of resource. |
| MgGovRule | A rule definition. |
| MgGovRuleSetType | The type of the Rule Set. |
| RuleSetDto | Rule Set data transfer object. |
| RuleSetParameters | Parameters for a Rule Set. |

### Error

Object

| Name | Type | Description |
| --- | --- | --- |
| code | string | Error code. |
| message | string | Error message. |

### MgGovEnvironmentValues

Object

Environment information.

| Name | Type | Description |
| --- | --- | --- |
| id | string | The ID of the environment. |
| name | string | The name of the environment. |
| type | string | The type of the environment. |

### MgGovErrorResponse

Object

Standard error response.

| Name | Type | Description |
| --- | --- | --- |
| error | Error |  |

### MgGovFilterType

Enumeration

The type of environment filter.

| Value | Description |
| --- | --- |
| NotSpecified |  |
| Include |  |
| Exclude |  |

### MgGovODataResponse

Object

OData response wrapper with continuation support.

| Name | Type | Description |
| --- | --- | --- |
| @odata.nextLink | string | The link to the next page of results. |
| value | RuleSetDto[] | The array of Rule Sets. |

### MgGovPolicyEnvironmentFilter

Object

Defines the environment filters.

| Name | Type | Description |
| --- | --- | --- |
| type | MgGovFilterType | The type of environment filter. |
| values | MgGovEnvironmentValues[] | The environment information. |

### MgGovResourceType

Enumeration

The type of resource.

| Value | Description |
| --- | --- |
| NotSpecified |  |
| Flow |  |
| App |  |
| AuthoringBot |  |
| UsersBot |  |

### MgGovRule

Object

A rule definition.

| Name | Type | Description |
| --- | --- | --- |
| id | string | The rule ID. |
| value | string | The rule value. |

### MgGovRuleSetType

Enumeration

The type of the Rule Set.

| Value | Description |
| --- | --- |
| NotSpecified |  |
| Sharing |  |
| AdminDigest |  |
| SolutionChecker |  |
| MakerOnboarding |  |
| Lifecycle |  |
| Copilot |  |
| CrossGeoCopilotDataMovement |  |
| GenerativeAISettings |  |
| CopilotAuth |  |
| FlowAutomationRestrictions |  |

### RuleSetDto

Object

Rule Set data transfer object.

| Name | Type | Description |
| --- | --- | --- |
| environmentFilter | MgGovPolicyEnvironmentFilter | Defines the environment filters. |
| id | string | The ID of the Rule Set. |
| lastModified | string (date-time) | The last modified timestamp. |
| parameters | RuleSetParameters[] | The Rule Set parameters. |

### RuleSetParameters

Object

Parameters for a Rule Set.

| Name | Type | Description |
| --- | --- | --- |
| resourceType | MgGovResourceType | The type of resource. |
| type | MgGovRuleSetType | The type of the Rule Set. |
| value | MgGovRule[] | The rule values. |