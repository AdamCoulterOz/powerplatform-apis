---
title: Dsr Compliance - Get Flow Runs Singleton - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Get flow runs for DSR export. Returns flow run records for a flow for DSR export. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/workflowsagent/dsr-compliance/get-flow-runs-singleton
platformId: 03386b73-82c0-82fd-70e4-46b3f6d01925
---

# Dsr Compliance - Get Flow Runs Singleton

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Get flow runs for DSR export. Returns flow run records for a flow for DSR export.

```http
GET https://api.powerplatform.com/workflowsagent/flows/{flowId}/flowRuns?api-version=2024-10-01
```

 With optional parameters: 

```http
GET https://api.powerplatform.com/workflowsagent/flows/{flowId}/flowRuns?continuationToken={continuationToken}&api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| flowId | path | True | string (uuid) | The flow ID. |
| api-version | query | True | string | The API version. |
| continuationToken | query |  | string | Continuation token for paging. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | DsrPagedResponse | Successful request. Flow runs returned. |
| 400 Bad Request |  | Bad request. Flow ID is not a valid GUID. |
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