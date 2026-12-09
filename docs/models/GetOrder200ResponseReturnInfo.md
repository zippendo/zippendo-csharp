# Zippendo.Model.GetOrder200ResponseReturnInfo
Return facts, on a return order only.

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**ApprovalStatus** | **string** | Whether the return waits for the merchant&#39;s approval. | 
**RefundStatus** | **string** | Where the refund for the return stands. | 
**SendYourself** | **bool** | The customer sends it themselves, so no return label is created for it. | 
**Lines** | [**List&lt;GetOrder200ResponseReturnInfoLinesInner&gt;**](GetOrder200ResponseReturnInfoLinesInner.md) | Why each line came back, and the condition it arrived in. | 
**OriginalOrder** | [**GetOrder200ResponseReturnInfoOriginalOrder**](GetOrder200ResponseReturnInfoOriginalOrder.md) |  | 
**Fee** | [**GetOrder200ResponseReturnInfoFee**](GetOrder200ResponseReturnInfoFee.md) |  | [optional] 
**Refund** | [**GetOrder200ResponseReturnInfoRefund**](GetOrder200ResponseReturnInfoRefund.md) |  | [optional] 
**CustomerTrackingNumber** | **string** | The tracking number the customer added to a return they send themselves. | 
**DecidedAt** | **string** | When it was approved or rejected (ISO 8601). | 
**RejectionReason** | **string** | Why it was rejected: used_or_worn, not_original_condition, missing_parts, outside_return_window, not_returnable or other. A return rejected before these existed may hold free text. | 
**RejectionNote** | **string** | The note sent to the customer with a rejection. | 
**ReceivedAt** | **string** | When it was marked as received (ISO 8601). | 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

