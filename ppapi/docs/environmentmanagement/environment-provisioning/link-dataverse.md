---
title: Environment Provisioning - Link Dataverse - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Links a Dataverse instance to an existing environment. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/environmentmanagement/environment-provisioning/link-dataverse
platformId: 14b4d49e-5be8-3655-73d9-cc6ca48afdd2
---

# Environment Provisioning - Link Dataverse

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Links a Dataverse instance to an existing environment.

```http
PATCH https://api.powerplatform.com/environmentmanagement/provisioning/environments/{environmentId}/link?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| environmentId | path | True | string | The ID of the environment to link Dataverse to. |
| api-version | query | True | string | The API version. |

## Request Body

Media Types: "application/json", "text/json", "application/\*+json"

| Name | Type | Description |
| --- | --- | --- |
| baseLanguageCode | integer (int32) | The base language code (e.g., 1033 for English). |
| currency | EnvironmentRequestCurrency | Currency settings for an environment. |
| domainName | string | The domain name. |
| securityGroupId | string | The security group ID. |
| templateMetadata | object | A JSON object payload customized for the selected templates. |
| templates | string[] | The templates to apply. |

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
| CreateEnvironmentRequestLinkedMetadata | Metadata for the linked Dataverse environment. |
| EnvironmentRequestCurrency | Currency settings for an environment. |
| FieldError | The error detail for a single field. |
| OperationErrorDetail | Structured error detail for a failed request. |
| ValidationResponse | Represents the response for validation of an operation. |

### CreateEnvironmentRequestLinkedMetadata

Object

Metadata for the linked Dataverse environment.

| Name | Type | Description |
| --- | --- | --- |
| baseLanguageCode | integer (int32) | The base language code (e.g., 1033 for English). |
| currency | EnvironmentRequestCurrency | Currency settings for an environment. |
| domainName | string | The domain name. |
| securityGroupId | string | The security group ID. |
| templateMetadata | object | A JSON object payload customized for the selected templates. |
| templates | string[] | The templates to apply. |

### EnvironmentRequestCurrency

Object

Currency settings for an environment.

| Name | Type | Description |
| --- | --- | --- |
| code | string | The currency code (e.g., USD). |
| name | string | The currency name. |
| precision | integer (int32) | The currency precision. |
| symbol | string | The currency symbol. |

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