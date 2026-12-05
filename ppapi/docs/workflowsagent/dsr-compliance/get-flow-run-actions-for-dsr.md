---
title: Dsr Compliance - Get Flow Run Actions For Dsr - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Get flow run actions for DSR export. Returns the action history for a specific flow run. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/workflowsagent/dsr-compliance/get-flow-run-actions-for-dsr
platformId: 8081f637-f968-e3bd-d951-c1ab8ce1d0ae
---

# Dsr Compliance - Get Flow Run Actions For Dsr

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Get flow run actions for DSR export. Returns the action history for a specific flow run.

```http
GET https://api.powerplatform.com/workflowsagent/aiFlows/{aiFlowId}/runs/{runId}/actions?api-version=2024-10-01
```

 With optional parameters: 

```http
GET https://api.powerplatform.com/workflowsagent/aiFlows/{aiFlowId}/runs/{runId}/actions?continuationToken={continuationToken}&api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| aiFlowId | path | True | string | The workflow ID. |
| runId | path | True | string | The run ID. |
| api-version | query | True | string | The API version. |
| continuationToken | query |  | integer (int64) | Byte offset continuation token for paging. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | DsrFlowRunsResponse | Successful request. Flow run action history returned.<br><br>Headers<br><br>Retry-After: string |
| 401 Unauthorized |  | Unauthorized. |
| 403 Forbidden |  | Forbidden. |
| 404 Not Found |  | Not found. Workflows environment not resolved or not enabled. |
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