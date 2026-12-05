---
title: Role Based Access Control - Delete Environment Role Assignment - REST API (Power Platform API) | Microsoft Learn
description: 'Delete environment role assignment. Deletes a role assignment by ID for the specified environment. Preview. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/authorization/role-based-access-control/delete-environment-role-assignment
platformId: a9a97007-0b29-4428-6480-01f89b496813
---

# Role Based Access Control - Delete Environment Role Assignment

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Delete environment role assignment. Deletes a role assignment by ID for the specified environment. Preview.

```http
DELETE https://api.powerplatform.com/authorization/environments/{environmentId}/roleAssignments/{roleAssignmentId}?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| environmentId | path | True | string | The unique identifier of the environment. |
| roleAssignmentId | path | True | string | The unique identifier of the role assignment. |
| api-version | query | True | string | The API version. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 204 No Content |  | Role assignment deleted successfully. |
| 400 Bad Request |  | Bad Request - The parameters are invalid. |
| 401 Unauthorized |  | Unauthorized - Invalid credentials or missing authentication. |
| 404 Not Found |  | Not Found - The role assignment does not exist. |
| 500 Internal Server Error |  | Internal Server Error - Unexpected server error. |

## Security

### oauth2

Microsoft Entra ID OAuth2

Type:  oauth2Flow:  implicitAuthorization URL:  https://login.microsoftonline.com/common/oauth2/authorize?resource=https://api.powerplatform.com

#### Scopes

| Name | Description |
| --- | --- |
| .default | .default |