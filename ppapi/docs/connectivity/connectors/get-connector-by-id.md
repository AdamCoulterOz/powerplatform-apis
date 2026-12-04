---
title: Connectors - Get Connector By Id - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Get connector by ID. Retrieves a specific connector by ID in the specified environment. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/connectivity/connectors/get-connector-by-id
platformId: 203b6ba7-1331-47cf-8658-365f4d1e49f5
---

# Connectors - Get Connector By Id

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Get connector by ID. Retrieves a specific connector by ID in the specified environment.

```http
GET https://api.powerplatform.com/connectivity/environments/{environmentId}/connectors/{connectorId}?$filter={$filter}&api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| connectorId | path | True | string | ID of the connector. |
| environmentId | path | True | string | ID of the environment. |
| $filter | query | True | string | Filter query to specify the environment. |
| api-version | query | True | string | The API version. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | GetConnectorByIdResponse | A specific connector in the specified environment. |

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
| GetConnectorByIdResponse |  |
| Interfaces |  |
| Metadata |  |
| Properties |  |
| Version |  |

### GetConnectorByIdResponse

Object

| Name | Type | Description |
| --- | --- | --- |
| id | string |  |
| name | string |  |
| properties | Properties |  |
| type | string |  |

### Interfaces

Object

| Name | Type | Description |
| --- | --- | --- |
|  |  |  |

### Metadata

Object

| Name | Type | Description |
| --- | --- | --- |
| allowSharing | boolean |  |
| brandColor | string |  |
| source | string |  |
| useNewApimVersion | string |  |
| version | Version |  |

### Properties

Object

| Name | Type | Description |
| --- | --- | --- |
| apiEnvironment | string |  |
| apiVersion | string |  |
| blobUrisAreProxied | boolean |  |
| capabilities | string[] |  |
| changedTime | string (date-time) |  |
| createdTime | string (date-time) |  |
| description | string |  |
| displayName | string |  |
| doNotUseApiHubNetRuntimeUrl | string (uri) |  |
| iconBrandColor | string |  |
| iconUri | string (uri) |  |
| interfaces | Interfaces |  |
| isCustomApi | boolean |  |
| metadata | Metadata |  |
| primaryRuntimeUrl | string (uri) |  |
| publisher | string |  |
| rateLimit | integer |  |
| releaseTag | string |  |
| runtimeUrls | string[] (uri) |  |
| tier | string |  |

### Version

Object

| Name | Type | Description |
| --- | --- | --- |
| current | string |  |
| previous | string |  |