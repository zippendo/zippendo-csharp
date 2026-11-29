# Zippendo.Model.ListShipments200ResponseDataInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | Unique shipment identifier. | 
**Reference** | **string** | Customer-facing shipment reference. | 
**Type** | **string** | Direction of the shipment relative to the organization. | 
**CarrierSettings** | [**ListShipments200ResponseDataInnerCarrierSettings**](ListShipments200ResponseDataInnerCarrierSettings.md) |  | 
**Status** | **string** | Lifecycle status of the shipment. | 
**CreatedAt** | **string** | Timestamp when the shipment was created. | 
**UpdatedAt** | **string** | Timestamp when the shipment was last updated. | 
**TrackingStatus** | **string** | The latest tracking status the carrier reported. Left out until the carrier reports one. | [optional] 
**BrandId** | **string** | Brand this record belongs to, or null when it is organization-wide | 
**Address** | [**ListShipments200ResponseDataInnerAddress**](ListShipments200ResponseDataInnerAddress.md) |  | [optional] 
**Origin** | [**ListShipments200ResponseDataInnerOrigin**](ListShipments200ResponseDataInnerOrigin.md) |  | 
**Destination** | [**ListShipments200ResponseDataInnerDestination**](ListShipments200ResponseDataInnerDestination.md) |  | 
**ShippingRule** | [**ListShipments200ResponseDataInnerShippingRule**](ListShipments200ResponseDataInnerShippingRule.md) |  | 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

