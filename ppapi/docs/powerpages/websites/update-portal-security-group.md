---
title: Websites - Update Portal Security Group - REST API (Power Platform API) | Microsoft Learn
description: 'Update security group for site visibility for a website. Update the security group for site visibility for a website. '
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/powerpages/websites/update-portal-security-group
platformId: 5a3f7707-641c-b20d-025f-3e0ed5555c36
---

# Websites - Update Portal Security Group

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Update security group for site visibility for a website. Update the security group for site visibility for a website.

```http
POST https://api.powerplatform.com/powerpages/environments/{environmentId}/websites/{id}/updatePortalSecurityGroup?api-version=2024-10-01
```

 With optional parameters: 

```http
POST https://api.powerplatform.com/powerpages/environments/{environmentId}/websites/{id}/updatePortalSecurityGroup?securityGroupId={securityGroupId}&api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| environmentId | path | True | string | The environment ID. |
| id | path | True | string | Website unique identifier (ID). |
| api-version | query | True | string | The API version. |
| securityGroupId | query |  | string | Security group ID. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK |  | Success |
| 400 Bad Request | ErrorMessage | Bad Request |
| 401 Unauthorized | ErrorMessage | Unauthorized |
| 404 Not Found | ErrorMessage | Not Found |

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
| Details |  |
| Error |  |
| ErrorMessage |  |

### Details

Object

| Name | Type | Description |
| --- | --- | --- |
| code | string | Error code |
| message | string | Error message |
| target | string | Target parameter |

### Error

Object

| Name | Type | Description |
| --- | --- | --- |
| code | string | Error code |
| details | Details[] |  |
| message | string | Error message |
| target | string | Target parameter |

### ErrorMessage

Object

| Name | Type | Description |
| --- | --- | --- |
| error | Error |  |