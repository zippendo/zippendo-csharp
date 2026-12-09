# Zippendo.Model.GetOrder200ResponseReturnOrdersInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**OrderId** | **string** | The return order&#39;s ID. | 
**OrderNumber** | **string** | The return order&#39;s number. | 
**Stage** | **string** | needs_approval: waits for the merchant&#39;s decision; open: approved or needing no approval, not yet received; received: marked received; rejected: rejected. | 
**SendYourself** | **bool** | The customer sends it themselves. | 
**ItemCount** | **long** | Units coming back. | 
**Reasons** | **List&lt;string&gt;** | The reasons given, in the portal&#39;s default language, each once. | 
**CreatedAt** | **string** | When the return was made (ISO 8601). | 
**Status** | **string** | The return order&#39;s status. | 
**OriginalOrder** | [**GetOrder200ResponseReturnInfoOriginalOrder**](GetOrder200ResponseReturnInfoOriginalOrder.md) |  | 
**CustomerName** | **string** | Customer name. | 
**CustomerEmail** | **string** | Customer email. | 
**TotalAmount** | **decimal** | What the returned items cost. | 
**Currency** | **string** | Currency of the amount. | 
**ShipmentStatus** | **string** | Status of its first return shipment, or null without one. | 
**ReceivedAt** | **string** | When it was marked received (ISO 8601). | 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

