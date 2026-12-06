---
title: Connectors - List Connectors - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - List connectors in environment. Retrieves a list of connectors in the specified environment. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/connectivity/connectors/list-connectors
platformId: 988fd237-a243-382b-a78f-f3ce4c2cd0cd
---

# Connectors - List Connectors

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

List connectors in environment. Retrieves a list of connectors in the specified environment.

```http
GET https://api.powerplatform.com/connectivity/environments/{environmentId}/connectors?$filter={$filter}&api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| environmentId | path | True | string | ID of the environment. |
| $filter | query | True | string | Filter query to specify the environment. |
| api-version | query | True | string | The API version. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | ListConnectorsResponse | A list of connectors in the specified environment. |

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
| ListConnectorsResponse |  |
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

### ListConnectorsResponse

Object

| Name | Type | Description |
| --- | --- | --- |
| value | GetConnectorByIdResponse[] |  |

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