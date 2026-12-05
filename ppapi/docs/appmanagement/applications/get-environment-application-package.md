---
title: Applications - Get Environment Application Package - REST API (Power Platform API) | Microsoft Learn
description: 'Get the list of application packages that are available for installation. Lists available app packages for a target environment with OData filtering. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/appmanagement/applications/get-environment-application-package
platformId: 959235d6-47ef-19e7-299a-c64a2a7efb36
---

# Applications - Get Environment Application Package

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Get the list of application packages that are available for installation. Lists available app packages for a target environment with OData filtering.

```http
GET https://api.powerplatform.com/appmanagement/environments/{environmentId}/applicationPackages?api-version=2024-10-01
```

 With optional parameters: 

```http
GET https://api.powerplatform.com/appmanagement/environments/{environmentId}/applicationPackages?appInstallState={appInstallState}&lcid={lcid}&api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| environmentId | path | True | string | Environment ID (not to be confused with Org ID). |
| api-version | query | True | string | The API version. |
| appInstallState | query |  | string | Application package install state. |
| lcid | query |  | string | Application package supported language ID. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | ApplicationPackageContinuationResponse | Success |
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
| ApplicationPackage |  |
| ApplicationPackageContinuationResponse |  |
| ApplicationVisibility | Application visibility |
| CatalogVisibility | Catalog visibility for the application |
| ErrorDetails |  |
| InstancePackageState | State of the instance package |

### ApplicationPackage

Object

| Name | Type | Description |
| --- | --- | --- |
| applicationDescription | string | Application description |
| applicationId | string (uuid) | Application ID |
| applicationName | string | Application name |
| applicationVisibility | ApplicationVisibility | Application visibility |
| catalogVisibility | CatalogVisibility | Catalog visibility for the application |
| customHandleUpgrade | boolean | Available package custom upgrade |
| endDateUtc | string (date-time) | End date for application package |
| id | string (uuid) | Package or instance package ID that maps to the app package ID |
| instancePackageId | string (uuid) | Instance package ID used only for install retry (e.g., reinstall). |
| lastError | ErrorDetails |  |
| learnMoreUrl | string | Learn more URL for the application |
| localizedDescription | string <br>maxLength: 1000 | Localized description for the application package |
| localizedName | string | Localized name of application package |
| platformMaxVersion | string | Available package platform maximum version |
| platformMinVersion | string | Available package platform minimum version |
| publisherId | string (uuid) | Publisher ID |
| publisherName | string | Publisher name |
| singlePageApplicationUrl | string | Single Page Application (SPA) URL associated with the application |
| startDateUtc | string (date-time) | Start date for application package |
| state | InstancePackageState | State of the instance package |
| supportedCountries | string[] | List of supported countries/regions for the application |
| uniqueName | string | Available package unique name or instance package unique name |
| version | string | Available package version or instance package version |

### ApplicationPackageContinuationResponse

Object

| Name | Type | Description |
| --- | --- | --- |
| @odata.nextLink | string |  |
| value | ApplicationPackage[] |  |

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

### CatalogVisibility

Enumeration

Catalog visibility for the application

| Value | Description |
| --- | --- |
| None |  |
| AdminCenter |  |
| Teams |  |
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