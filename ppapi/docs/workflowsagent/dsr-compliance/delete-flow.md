---
title: Dsr Compliance - Delete Flow - REST API (Power Platform API) | Microsoft Learn
description: 'Delete a flow for DSR compliance. Deletes a flow in the M365 Copilot workflows environment for DSR compliance. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/workflowsagent/dsr-compliance/delete-flow
platformId: e3e2315d-c109-b3f4-66b5-dfdb7f94ba78
---

# Dsr Compliance - Delete Flow

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Delete a flow for DSR compliance. Deletes a flow in the M365 Copilot workflows environment for DSR compliance.

```http
DELETE https://api.powerplatform.com/workflowsagent/flows/{flowId}?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| flowId | path | True | string (uuid) | The flow ID. |
| api-version | query | True | string | The API version. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 204 No Content |  | Successfully deleted. |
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