# Zippendo.Model.ListOrders200ResponseDataInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | Unique order ID. | 
**OrderNumber** | **string** | Human-readable order number. | 
**Status** | **string** | Order fulfillment status derived from its shipments. | 
**ShipmentCount** | **long** | Number of shipments created for the order. | 
**OrderChannel** | [**ListOrders200ResponseDataInnerOrderChannel**](ListOrders200ResponseDataInnerOrderChannel.md) |  | 
**CreatedAt** | **string** | Creation timestamp (ISO 8601). | 
**UpdatedAt** | **string** | Last update timestamp (ISO 8601). | 
**CustomerName** | **string** | Customer full name. | [optional] 
**CustomerEmail** | **string** | Customer email address. | [optional] 
**Type** | **string** | Whether the order is a sale or a return of one. | [optional] 
**BrandId** | **string** | Brand this record belongs to, or null when it is organization-wide | 
**SubtotalAmount** | **decimal** | Order subtotal before shipping and tax. | [optional] 
**TotalAmount** | **decimal** | Order grand total. | [optional] 
**Currency** | **string** | ISO 4217 currency code. | [optional] 
**Destination** | [**ListOrders200ResponseDataInnerDestination**](ListOrders200ResponseDataInnerDestination.md) |  | 
**ShippingRule** | [**ListOrders200ResponseDataInnerShippingRule**](ListOrders200ResponseDataInnerShippingRule.md) |  | 
**TrackingStatus** | **string** | Where the order&#39;s parcels are, from the tracking of its outbound shipments. With several shipments, an exception or a return shows first, then the shipment furthest behind. Left out while part of the order is not sent yet or has no tracking status. | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

