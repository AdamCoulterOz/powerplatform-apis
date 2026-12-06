---
title: Dsr Compliance - Get Flow Run Actions With Environment - REST API (Power Platform API) | Microsoft Learn
description: 'Get flow run actions for DSR export (environment-scoped). Returns action history for a flow run in an environment. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/workflowsagent/dsr-compliance/get-flow-run-actions-with-environment
platformId: 3df7dfbd-ed11-d9c9-19a0-acc1a6d1026f
---

# Dsr Compliance - Get Flow Run Actions With Environment

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Get flow run actions for DSR export (environment-scoped). Returns action history for a flow run in an environment.

```http
GET https://api.powerplatform.com/workflowsagent/environments/{environmentId}/aiFlows/{aiFlowId}/runs/{runId}/actions?api-version=2024-10-01
```

 With optional parameters: 

```http
GET https://api.powerplatform.com/workflowsagent/environments/{environmentId}/aiFlows/{aiFlowId}/runs/{runId}/actions?continuationToken={continuationToken}&api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| aiFlowId | path | True | string | The workflow ID. |
| environmentId | path | True | string | The environment ID. |
| runId | path | True | string | The run ID. |
| api-version | query | True | string | The API version. |
| continuationToken | query |  | integer (int64) | Byte offset continuation token for paging. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | DsrFlowRunsResponse | Successful request. Flow run action history returned.<br><br>Headers<br><br>Retry-After: string |
| 401 Unauthorized |  | Unauthorized. |
| 403 Forbidden |  | Forbidden. User does not have read access to the flow run. |
| 404 Not Found |  | Not found. Feature is not enabled for this environment. |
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

| Name | Description |
| --- | --- |
| DsrFlowRunData | Action event data for a single flow run. |
| DsrFlowRunsResponse | Response containing flow run action history for DSR export. |

### DsrFlowRunData

Object

Action event data for a single flow run.

| Name | Type | Description |
| --- | --- | --- |
| actionEvents | ActionEvent[] | List of action events in the run. |
| runId | string | The run ID. |

### DsrFlowRunsResponse

Object

Response containing flow run action history for DSR export.

| Name | Type | Description |
| --- | --- | --- |
| flowId | string | The workflow ID. |
| nextLink | string | URL to retrieve the next page of results, if available. |
| value | DsrFlowRunData[] | List of flow run data entries. |