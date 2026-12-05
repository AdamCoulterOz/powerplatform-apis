---
title: ISV Contract - Delete ISV Contract - REST API (Power Platform API) | Microsoft Learn
description: 'Learn more about Power Platform API service - Delete an ISV contract. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/licensing/isv-contract/delete-isv-contract
platformId: de80e52f-a633-cff0-534b-256ed8a2f282
---

# ISV Contract - Delete ISV Contract

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Delete an ISV contract.

```http
DELETE https://api.powerplatform.com/licensing/isvContracts/{isvContractId}?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| isvContractId | path | True | string | The ISV contract ID. |
| api-version | query | True | string | The API version. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 204 No Content |  | Success |
| 400 Bad Request |  | Bad Request |
| 401 Unauthorized |  | Unauthorized |
| 403 Forbidden |  | Forbidden |
| 404 Not Found |  | Not Found |

## Security

### oauth2

Microsoft Entra ID OAuth2

Type:  oauth2Flow:  implicitAuthorization URL:  https://login.microsoftonline.com/common/oauth2/authorize?resource=https://api.powerplatform.com

#### Scopes

| Name | Description |
| --- | --- |
| .default | .default |