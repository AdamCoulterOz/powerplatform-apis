---
title: Dsr Compliance - Get Prompts - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Get AI model prompts for DSR export. Returns AI prompt records for DSR compliance export. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/workflowsagent/dsr-compliance/get-prompts
platformId: 5df01cc1-67e7-f4f9-2628-86f832039529
---

# Dsr Compliance - Get Prompts

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Get AI model prompts for DSR export. Returns AI prompt records for DSR compliance export.

```http
GET https://api.powerplatform.com/workflowsagent/prompts?api-version=2024-10-01
```

 With optional parameters: 

```http
GET https://api.powerplatform.com/workflowsagent/prompts?continuationToken={continuationToken}&api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| api-version | query | True | string | The API version. |
| continuationToken | query |  | string | Continuation token for paging. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | DsrPagedResponse | Successful request. Prompts returned. |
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