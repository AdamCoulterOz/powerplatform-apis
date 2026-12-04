---
title: Applications - Install Application Package - REST API (Power Platform API) | Microsoft Learn
description: 'Start the installation of an application package in the target environment. Installs an app package by unique name into a target environment. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/appmanagement/applications/install-application-package
platformId: 21993001-cff0-7b68-e732-921d7eb3b34e
---

# Applications - Install Application Package

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Start the installation of an application package in the target environment. Installs an app package by unique name into a target environment.

```http
POST https://api.powerplatform.com/appmanagement/environments/{environmentId}/applicationPackages/{uniqueName}/install?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| environmentId | path | True | string | Environment ID (not to be confused with the organization ID). |
| uniqueName | path | True | string | Package unique name. |
| api-version | query | True | string | The API version. |

## Request Body

| Name | Type | Description |
| --- | --- | --- |
| payloadValue | string |  |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | InstancePackage | Success |
| 202 Accepted |  | Success |
| 400 Bad Request |  | Bad Request |
| 401 Unauthorized |  | Unauthorized |
| 403 Forbidden |  | Forbidden |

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
| ApplicationVisibility | Application visibility |
| ErrorDetails |  |
| InstancePackage |  |
| InstancePackageOperation |  |
| InstancePackageState | State of the instance package |
| TpsInstallRequestPayload | Payload to be sent during installation of the package |

### ApplicationVisibility

Enumeration

Application visibility

| Value | Description |
| --- | --- |
| None |  |
| CrmAdminCenter |  |
| BapAdminCenter |  |
| OneAdminCenter |  |
| All |  |

### ErrorDetails

Object

| Name | Type | Description |
| --- | --- | --- |
| errorCode | integer (int32) | Error code from Dataverse |
| errorName | string | Error name |
| message | string | Error message |
| source | string | Source of the error |
| statusCode | integer (int32) | Status code for error |
| type | string | Error type |

### InstancePackage

Object

| Name | Type | Description |
| --- | --- | --- |
| applicationDescription | string | Application description associated with the instance package |
| applicationId | string (uuid) | Application ID associated with the instance package |
| applicationName | string | Application name associated with the instance package |
| applicationVisibility | ApplicationVisibility | Application visibility |
| customHandleUpgrade | boolean | Custom handle upgrade flag for the application |
| id | string (uuid) | Instance package ID |
| lastOperation | InstancePackageOperation |  |
| learnMoreUrl | string | Learn more URL for the application |
| localizedDescription | string | Localized description of application |
| localizedName | string | Localized name of application |
| packageId | string (uuid) | Package ID |
| packageUniqueName | string | Package unique name. |
| packageVersion | string | Package version |
| publisherId | string (uuid) | Publisher ID |
| publisherName | string | Publisher name for the application |
| singlePageApplicationUrl | string | Single Page Application (SPA) URL |
| termsOfServiceBlobUris | string[] | Terms of service for the application |

### InstancePackageOperation

Object

| Name | Type | Description |
| --- | --- | --- |
| createdOn | string (date-time) | Date and time for creation of the instance package operation |
| errorDetails | ErrorDetails |  |
| instancePackageId | string (uuid) | Instance package ID |
| modifiedOn | string (date-time) | Date and time for modification of the instance package operation |
| operationId | string (uuid) | Operation ID for the operation triggered on the instance package |
| state | InstancePackageState | State of the instance package |
| statusMessage | string | Status message |

### InstancePackageState

Enumeration

State of the instance package

| Value | Description |
| --- | --- |
| None |  |
| Installed |  |
| Uninstalled |  |
| InstallRequested |  |
| UninstallRequested |  |
| InstallFailed |  |
| UninstallFailed |  |
| Installing |  |
| Uninstalling |  |
| InstallScheduled |  |
| InstallRetrying |  |
| TemplateInstalled |  |

### TpsInstallRequestPayload

Object

Payload to be sent during installation of the package

| Name | Type | Description |
| --- | --- | --- |
| payloadValue | string |  |