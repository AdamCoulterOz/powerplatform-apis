---
title: Dsr Compliance - Delete Approval - REST API (Power Platform API) | Microsoft Learn
description: 'Delete an approval for DSR compliance. Deletes an approval and associated records for DSR compliance. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/workflowsagent/dsr-compliance/delete-approval
platformId: 7624c204-2292-e29b-6a5c-4f451de96c52
---

# Dsr Compliance - Delete Approval

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Delete an approval for DSR compliance. Deletes an approval and associated records for DSR compliance.

```http
DELETE https://api.powerplatform.com/workflowsagent/approvals/{approvalId}?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| approvalId | path | True | string (uuid) | The approval ID. |
| api-version | query | True | string | The API version. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 204 No Content |  | Successfully deleted. |
| 400 Bad Request |  | Bad request. Approval ID is not a valid GUID. |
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