---
title: Dsr Compliance - Delete Prompt - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Delete an AI model prompt for DSR compliance. Deletes an AI model prompt for DSR compliance. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/workflowsagent/dsr-compliance/delete-prompt
platformId: faa6293b-6765-d521-0048-448b352d5f00
---

# Dsr Compliance - Delete Prompt

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Delete an AI model prompt for DSR compliance. Deletes an AI model prompt for DSR compliance.

```http
DELETE https://api.powerplatform.com/workflowsagent/prompts/{promptId}?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| promptId | path | True | string (uuid) | The AI model prompt ID. |
| api-version | query | True | string | The API version. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 204 No Content |  | Successfully deleted. |
| 400 Bad Request |  | Bad request. Prompt ID is not a valid GUID. |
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