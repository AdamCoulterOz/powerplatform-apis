---
title: Dsr Compliance - Get Run History Data - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Get run history customer data for DSR export. Returns run history customer data for a flow run. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/workflowsagent/dsr-compliance/get-run-history-data
platformId: be65716a-78f2-4c44-9ebb-f6fcc65b0339
---

# Dsr Compliance - Get Run History Data

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Get run history customer data for DSR export. Returns run history customer data for a flow run.

```http
GET https://api.powerplatform.com/workflowsagent/flows/{flowId}/runs/{runId}/runHistoryData?api-version=2024-10-01
```

 With optional parameters: 

```http
GET https://api.powerplatform.com/workflowsagent/flows/{flowId}/runs/{runId}/runHistoryData?continuationToken={continuationToken}&api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| flowId | path | True | string (uuid) | The flow ID. |
| runId | path | True | string | The run ID. |
| api-version | query | True | string | The API version. |
| continuationToken | query |  | string | Base64-encoded continuation token for paging. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | DsrPagedResponse | Successful request. Run history data returned. |
| 400 Bad Request |  | Bad request. |
| 401 Unauthorized |  | Unauthorized. |
| 404 Not Found |  | Not found. M365 Copilot workflows environment could not be resolved. |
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