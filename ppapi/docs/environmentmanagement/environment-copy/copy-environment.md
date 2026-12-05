---
title: Environment Copy - Copy Environment - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Copy the environment from the specified source to the target. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/environmentmanagement/environment-copy/copy-environment
platformId: 7db862c2-37ce-fe3e-1955-0e609ed2cbbf
---

# Environment Copy - Copy Environment

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Copy the environment from the specified source to the target.

```http
POST https://api.powerplatform.com/environmentmanagement/environments/{targetEnvironmentId}/copy?api-version=2024-10-01
```

 With optional parameters: 

```http
POST https://api.powerplatform.com/environmentmanagement/environments/{targetEnvironmentId}/copy?ValidateOnly={ValidateOnly}&ValidateProperties={ValidateProperties}&api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| targetEnvironmentId | path | True | string | The ID of the target environment that will be overwritten. |
| api-version | query | True | string | The API version. |
| ValidateOnly | query |  | boolean | When true, validates the request without executing it. Use with validateProperties to validate only specific fields; if validateProperties is empty, the entire request is validated. Defaults to false (validate and execute). |
| ValidateProperties | query |  | string | A comma-separated list of property names to validate (e.g. "property1,property2"). Applies only when validateOnly is true. |

## Request Body

Media Types: "application/json", "text/json", "application/\*+json"

| Name | Required | Type | Description |
| --- | --- | --- | --- |
| copyType | True | CopyType | Represents the type of copy operation. |
| sourceEnvironmentId | True | string | Source environment ID to copy from. |
| copyOptions |  | CopyRequestOptions | Optional inputs for copy request. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 202 Accepted |  | Accepted |
| 400 Bad Request | ValidationResponse | Bad Request |
| 401 Unauthorized |  | Unauthorized |
| 403 Forbidden |  | Forbidden |
| 429 Too Many Requests |  | Too Many Requests |
| Other Status Codes | ValidationResponse | Conflict |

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
| CopyRequest | Request model for copying an environment. |
| CopyRequestOptions | Optional inputs for copy request. |
| CopyType | Represents the type of copy operation. |
| FieldError | The error detail for a single field. |
| OperationErrorDetail | Structured error detail for a failed request. |
| ValidationResponse | Represents the response for validation of an operation. |

### CopyRequest

Object

Request model for copying an environment.

| Name | Type | Description |
| --- | --- | --- |
| copyOptions | CopyRequestOptions | Optional inputs for copy request. |
| copyType | CopyType | Represents the type of copy operation. |
| sourceEnvironmentId | string | Source environment ID to copy from. |

### CopyRequestOptions

Object

Optional inputs for copy request.

| Name | Type | Description |
| --- | --- | --- |
| environmentNameToOverride | string | Environment name to override on target environment. |
| executeAdvancedCopyForFinanceAndOperations | boolean | Boolean flag to execute advanced copy for Finance and Operations data. |
| securityGroupIdToOverride | string | Security group ID to override on target environment. |
| skipAuditData | boolean | Boolean flag to skip audit data for copy. |

### CopyType

Enumeration

Represents the type of copy operation.

| Value | Description |
| --- | --- |
| Minimal |  |
| Full |  |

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

### ValidationResponse

Object

Represents the response for validation of an operation.

| Name | Type | Description |
| --- | --- | --- |
| errorDetail | OperationErrorDetail | Structured error detail for a failed request. |