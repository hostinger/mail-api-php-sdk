# Hostinger\DraftsApi

All URIs are relative to https://api.mail.hostinger.com, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createDraft()**](DraftsApi.md#createDraft) | **POST** /api/v1/mailboxes/{mailboxResourceId}/drafts | Create draft |
| [**updateDraft()**](DraftsApi.md#updateDraft) | **PUT** /api/v1/mailboxes/{mailboxResourceId}/drafts/{uid} | Update draft |


## `createDraft()`

```php
createDraft($mailboxResourceId, $v1DraftsRequest): \Hostinger\Model\V1DraftsResource
```

Create draft

Save a message to the Drafts folder of the managed mailbox without sending it. Use it instead of sending when a person should review the message first: they open the draft in their mail client, edit it if needed and send it themselves. Nothing is delivered to the recipients. The response gives the uid and folder of the draft, which address it on the message endpoints.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\DraftsApi(config: $config);
$mailboxResourceId = AC1a2b3c4d5e6f7g; // string | Resource ID of the managed mailbox the bearer token is authorized for.
$v1DraftsRequest = new \Hostinger\Model\V1DraftsRequest(); // \Hostinger\Model\V1DraftsRequest

try {
    $result = $apiInstance->createDraft($mailboxResourceId, $v1DraftsRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DraftsApi->createDraft: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **mailboxResourceId** | **string**| Resource ID of the managed mailbox the bearer token is authorized for. | |
| **v1DraftsRequest** | [**\Hostinger\Model\V1DraftsRequest**](../Model/V1DraftsRequest.md)|  | |

### Return type

[**\Hostinger\Model\V1DraftsResource**](../Model/V1DraftsResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateDraft()`

```php
updateDraft($mailboxResourceId, $uid, $v1DraftsRequest): \Hostinger\Model\V1DraftsResource
```

Update draft

Replace a draft in the Drafts folder of the managed mailbox with new content. The body is the complete new draft, not a patch: a field left out is empty in the result, attachments included. The draft gets a new uid, returned in the response, and the uid in the path stops existing, so use the returned uid for any later call. Nothing is delivered to the recipients.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer authorization: BearerAuth
$config = Hostinger\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new Hostinger\Api\DraftsApi(config: $config);
$mailboxResourceId = AC1a2b3c4d5e6f7g; // string | Resource ID of the managed mailbox the bearer token is authorized for.
$uid = 42; // int | UID of the draft to replace, as returned when it was created or last updated.
$v1DraftsRequest = new \Hostinger\Model\V1DraftsRequest(); // \Hostinger\Model\V1DraftsRequest

try {
    $result = $apiInstance->updateDraft($mailboxResourceId, $uid, $v1DraftsRequest);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling DraftsApi->updateDraft: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **mailboxResourceId** | **string**| Resource ID of the managed mailbox the bearer token is authorized for. | |
| **uid** | **int**| UID of the draft to replace, as returned when it was created or last updated. | |
| **v1DraftsRequest** | [**\Hostinger\Model\V1DraftsRequest**](../Model/V1DraftsRequest.md)|  | |

### Return type

[**\Hostinger\Model\V1DraftsResource**](../Model/V1DraftsResource.md)

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
