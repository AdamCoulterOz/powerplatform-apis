---
title: Finance And Operations Properties - Get Fin Ops Properties - REST API (Power Platform API) | Microsoft Learn
description: Get Finance and Operations environment properties. Retrieves Finance and Operations environment properties such as AOS counts, deployment type, and demo dataset
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/dynamics/finance-and-operations-properties/get-fin-ops-properties
platformId: cccc0bd4-a7df-ab28-925c-689372743316
---

# Finance And Operations Properties - Get Fin Ops Properties

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Get Finance and Operations environment properties. Retrieves Finance and Operations environment properties such as AOS counts, deployment type, and demo dataset.

```http
GET https://api.powerplatform.com/dynamics/environments/{environmentId}/finopsproperties?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| environmentId | path | True | string (uuid) | The unique identifier of the environment. |
| api-version | query | True | string | The API version. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | FinOpsPropertiesResponse | Successfully retrieved Finance and Operations properties. |
| 400 Bad Request | FinOpsErrorResponse | Bad Request. |
| 401 Unauthorized | FinOpsErrorResponse | Unauthorized. |
| 403 Forbidden | FinOpsErrorResponse | Forbidden. |
| 404 Not Found | FinOpsErrorResponse | Not Found. |
| 500 Internal Server Error | FinOpsErrorResponse | Internal Server Error. |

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
| FinOpsDeploymentCategory | The deployment category of a Finance and Operations environment. |
| FinOpsErrorResponse | Standard error response. |
| FinOpsPropertiesResponse | Finance and Operations environment properties response. |

### Error

Object

| Name | Type | Description |
| --- | --- | --- |
| code | string | Error code. |
| message | string | Error message. |

### FinOpsDeploymentCategory

Enumeration

The deployment category of a Finance and Operations environment.

| Value | Description |
| --- | --- |
| UnifiedDeveloper |  |
| UnifiedSandbox |  |
| UnifiedProduction |  |
| LCSSandbox |  |
| LCSProduction |  |
| Trial |  |
| Unknown |  |

### FinOpsErrorResponse

Object

Standard error response.

| Name | Type | Description |
| --- | --- | --- |
| error | Error |  |

### FinOpsPropertiesResponse

Object

Finance and Operations environment properties response.

| Name | Type | Description |
| --- | --- | --- |
| appId | string | The Finance and Operations environment ID (AppId). |
| demoDataset | string | The demo dataset name for the environment. |
| deploymentType | FinOpsDeploymentCategory | The deployment category of a Finance and Operations environment. |
| lastObservedAOSCount | integer (int32) | The last observed interactive AOS instance count. |
| lastObservedBatchAOSCount | integer (int32) | The last observed batch (non-interactive) AOS instance count. |
| maxAOSCount | string | The maximum number of interactive AOS instances configured for the environment. |
| maxBatchAOSCount | string | The maximum number of batch (non-interactive) AOS instances configured for the environment. |