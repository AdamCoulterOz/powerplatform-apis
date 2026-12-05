---
title: Dsr Compliance - Get Run History Data Non Singleton - REST API (Power Platform API) | Microsoft Learn
description: 'Get run history customer data for DSR export (environment-scoped). Returns run history data for a flow run in an environment. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/workflowsagent/dsr-compliance/get-run-history-data-non-singleton
platformId: f7103137-022b-6958-a000-9532157fe559
---

# Dsr Compliance - Get Run History Data Non Singleton

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Get run history customer data for DSR export (environment-scoped). Returns run history data for a flow run in an environment.

```http
GET https://api.powerplatform.com/workflowsagent/environments/{environmentId}/flows/{flowId}/runs/{runId}/runHistoryData?api-version=2024-10-01
```

 With optional parameters: 

```http
GET https://api.powerplatform.com/workflowsagent/environments/{environmentId}/flows/{flowId}/runs/{runId}/runHistoryData?continuationToken={continuationToken}&api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| environmentId | path | True | string | The environment ID. |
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