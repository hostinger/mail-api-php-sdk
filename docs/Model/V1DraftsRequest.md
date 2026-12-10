# # V1DraftsRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**to** | **string[]** | Primary recipient email addresses. |
**displayName** | **string** | Sender display name shown in the From header alongside the mailbox address. |
**cc** | **string[]** | Carbon-copy recipient email addresses. |
**bcc** | **string[]** | Blind-carbon-copy recipient email addresses. |
**subject** | **string** | Message subject line. |
**text** | **string** | Plain-text body. text and html together are limited to 2 MiB. |
**html** | **string** | HTML body. Inline images are referenced via cid: URLs matching attachment cid values. text and html together are limited to 2 MiB. |
**attachments** | [**\Hostinger\Model\V1SendAttachment[]**](V1SendAttachment.md) | Files to attach, at most 100 and 30 MiB for the whole message. Inline images set cid; regular attachments omit it. |

[[Back to Model list]](../../README.md#models) [[Back to API list]](../../README.md#endpoints) [[Back to README]](../../README.md)
