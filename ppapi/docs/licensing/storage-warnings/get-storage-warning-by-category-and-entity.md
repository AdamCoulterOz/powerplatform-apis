---
title: Storage Warnings - Get Storage Warning By Category And Entity - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Storage warning thresholds filtered by category and storage entity name. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/licensing/storage-warnings/get-storage-warning-by-category-and-entity
platformId: e94fdc15-ba13-b03e-4765-5f23fd896a5d
---

# Storage Warnings - Get Storage Warning By Category And Entity

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Storage warning thresholds filtered by category and storage entity name.

```http
GET https://api.powerplatform.com/licensing/storageWarning/{storageCategory}/{entityName}?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| entityName | path | True | string | The name of the entity. |
| storageCategory | path | True | string | The storage category value. |
| api-version | query | True | string | The API version. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | StorageWarningThresholdsDocument[] | Success |
| 404 Not Found | LicensingProblemDetails | Not Found |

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
| LicensingProblemDetails |  |
| StorageWarningThresholds |  |
| StorageWarningThresholdsDocument |  |

### LicensingProblemDetails

Object

| Name | Type | Description |
| --- | --- | --- |
| detail | string |  |
| instance | string |  |
| status | integer (int32) |  |
| title | string |  |
| type | string |  |

### StorageWarningThresholds

Object

| Name | Type | Description |
| --- | --- | --- |
| storageCategory | string |  |
| storageEntity | string |  |
| thresholdInMB | integer (int32) |  |
| warningMessageConstKey | string |  |

### StorageWarningThresholdsDocument

Object

| Name | Type | Description |
| --- | --- | --- |
| isActive | boolean |  |
| storageCategory | string |  |
| storageEntity | string |  |
| thresholds | StorageWarningThresholds[] |  |