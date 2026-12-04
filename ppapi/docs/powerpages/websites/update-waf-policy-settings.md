---
title: Websites - Update Waf Policy Settings - REST API (Power Platform API) | Microsoft Learn
description: Update web application firewall policy settings on a Power Pages website. Updates policy-level web application firewall settings (enforcement mode and JavaScrip
canonicalUrl: https://learn.microsoft.com/en-us/rest/api/power-platform/powerpages/websites/update-waf-policy-settings
platformId: 3a0918e2-e143-0a9c-a9f7-b78f771f9550
---

# Websites - Update Waf Policy Settings

- Service:
    - Power Platform API

- API Version:
    - 2024-10-01

Update web application firewall policy settings on a Power Pages website. Updates policy-level web application firewall settings (enforcement mode and JavaScript/CAPTCHA challenge cookie lifetimes) on the given website. Only the fields provided in the request body are applied; omitted fields are left unchanged.

```http
PUT https://api.powerplatform.com/powerpages/environments/{environmentId}/websites/{id}/updateWafPolicySettings?api-version=2024-10-01
```

## URI Parameters

| Name | In | Required | Type | Description |
| --- | --- | --- | --- | --- |
| environmentId | path | True | string | The environment ID. |
| id | path | True | string | Website unique identifier (ID). |
| api-version | query | True | string | The API version. |

## Request Body

| Name | Type | Description |
| --- | --- | --- |
| captchaExpirationInMinutes | integer (int32) | CAPTCHA challenge cookie validity lifetime in minutes. The accepted range is validated by Azure Front Door. |
| javascriptChallengeExpirationInMinutes | integer (int32) | JavaScript challenge cookie validity lifetime in minutes. The accepted range is validated by Azure Front Door. |
| mode | enum:<br>- Prevention<br>- Detection | Web application firewall enforcement mode. Prevention blocks matching requests; Detection only logs them. |

## Responses

| Name | Type | Description |
| --- | --- | --- |
| 200 OK | WebApplicationFirewallPolicySettings | OK |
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
| WebApplicationFirewallPolicySettings | Policy-level web application firewall settings. All properties are optional; only the properties provided are applied, and any omitted property is left unchanged. |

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

### WebApplicationFirewallPolicySettings

Object

Policy-level web application firewall settings. All properties are optional; only the properties provided are applied, and any omitted property is left unchanged.

| Name | Type | Description |
| --- | --- | --- |
| captchaExpirationInMinutes | integer (int32) | CAPTCHA challenge cookie validity lifetime in minutes. The accepted range is validated by Azure Front Door. |
| javascriptChallengeExpirationInMinutes | integer (int32) | JavaScript challenge cookie validity lifetime in minutes. The accepted range is validated by Azure Front Door. |
| mode | enum:<br>- Detection<br>- Prevention | Web application firewall enforcement mode. Prevention blocks matching requests; Detection only logs them. |