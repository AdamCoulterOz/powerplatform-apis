---
title: Environment Backup - Create Environment Backup - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Creates a backup of the specified environment. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/environmentmanagement/environment-backup/create-environment-backup
platformId: 4f7cdc28-75ae-91e6-bf71-e654740a4aae
---

# Environment Backup - Create Environment Backup

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Creates a backup of the specified environment.

```http
POST https://api.powerplatform.com/environmentmanagement/environments/{environmentId}/backups?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| environmentId | path | True | string | The ID of the environment. |
| api-version | query | True | string | The API version. |

## Request Body

Media Types: "application/json", "text/json", "application/\*+json"

| Name | Required | Type | Description |
| --- | --- | --- | --- |
| label | True | string | The label for the manually created backup. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 201 Created | EnvironmentBackup | Created<br><br>Media Types: "text/plain", "application/json", "text/json" |
| 400 Bad Request | ValidationResponse | Bad Request<br><br>Media Types: "text/plain", "application/json", "text/json" |
| 401 Unauthorized |  | Unauthorized<br><br>Media Types: "text/plain", "application/json", "text/json" |
| 403 Forbidden |  | Forbidden<br><br>Media Types: "text/plain", "application/json", "text/json" |
| 429 Too Many Requests |  | Too Many Requests<br><br>Media Types: "text/plain", "application/json", "text/json" |
| Other Status Codes | ValidationResponse | Conflict<br><br>Media Types: "text/plain", "application/json", "text/json" |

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
| CreateBackupRequest | Request model for creating a backup. |
| EnvironmentBackup | Represents an environment backup. |
| FieldError | The error detail for a single field. |
| OperationErrorDetail | Structured error detail for a failed request. |
| UserIdentity | Represents the identity of a user. |
| ValidationResponse | Represents the response for validation of an operation. |

### CreateBackupRequest

Object

Request model for creating a backup.

| Name | Type | Description |
| --- | --- | --- |
| label | string | The label for the manually created backup. |

### EnvironmentBackup

Object

Represents an environment backup.

| Name | Type | Description |
| --- | --- | --- |
| backupExpiryDateTime | string (date-time) | The backup expiry date time. |
| backupPointDateTime | string (date-time) | The backup point date time. |
| createdBy | UserIdentity | Represents the identity of a user. |
| id | string | The identifier of the environment backup. |
| label | string | The label for the manually created backup. |

### FieldError

Object

The error detail for a single field.

| Name | Type | Description |
| --- | --- | --- |
| errorMessages | string[] | The error messages describing what is wrong with the field. |
| suggestedValue | string | A suggested or accepted value that would resolve the error. |

### OperationErrorDetail

Object

Structured error detail for a failed request.

| Name | Type | Description |
| --- | --- | --- |
| code | string | The error code. |
| fieldErrors | &lt;string, FieldError&gt; | Per-field error detail, keyed by field name. |

### UserIdentity

Object

Represents the identity of a user.

| Name | Type | Description |
| --- | --- | --- |
| displayName | string | The display name of the user. |
| tenantId | string | The tenant ID of the user. |
| type | string | The type of the user identity (e.g., User). |
| userId | string | The ID of the user. |

### ValidationResponse

Object

Represents the response for validation of an operation.

| Name | Type | Description |
| --- | --- | --- |
| errorDetail | OperationErrorDetail | Structured error detail for a failed request. |