---
title: Dsr Compliance - Get Flow Runs Non Singleton - REST API (Power Platform API) | Microsoft Learn
description: 'Get flow runs for DSR export (environment-scoped). Returns flow run records for a flow in an environment. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/workflowsagent/dsr-compliance/get-flow-runs-non-singleton
platformId: b6bcc141-f662-d8ea-9e55-faa53a9a85fc
---

# Dsr Compliance - Get Flow Runs Non Singleton

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Get flow runs for DSR export (environment-scoped). Returns flow run records for a flow in an environment.

```http
GET https://api.powerplatform.com/workflowsagent/environments/{environmentId}/flows/{flowId}/flowRuns?api-version=2024-10-01
```

 With optional parameters: 

```http
GET https://api.powerplatform.com/workflowsagent/environments/{environmentId}/flows/{flowId}/flowRuns?continuationToken={continuationToken}&api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| environmentId | path | True | string | The environment ID. |
| flowId | path | True | string (uuid) | The flow ID. |
| api-version | query | True | string | The API version. |
| continuationToken | query |  | string | Continuation token for paging. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | DsrPagedResponse | Successful request. Flow runs returned. |
| 400 Bad Request |  | Bad request. |
| 401 Unauthorized |  | Unauthorized. |
| 404 Not Found |  | Not found. Specified environment could not be found. |
| 500 Internal Server Error |  | Internal server error. |

## Security

### oauth2

Microsoft Entra ID OAuth2

Type:  oauth2Flow:  implicitAuthorization URL:  https://login.microsoftonline.com/common/oauth2/authorize?resource=https://api.powerplatform.com

#### Scopes

| Name | Description |
| --- | --- |
| .default | .default |

## Definitions

### DsrPagedResponse

Object

Generic paged response for DSR compliance APIs.

| Name | Type | Description |
| --- | --- | --- |
| nextLink | string | URL to retrieve the next page of results, if available. |
| value | object[] | Collection of records. Structure varies by resource type. |