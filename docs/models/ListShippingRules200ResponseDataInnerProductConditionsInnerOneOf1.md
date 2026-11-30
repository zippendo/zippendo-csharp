# Zippendo.Model.ListShippingRules200ResponseDataInnerProductConditionsInnerOneOf1

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | Condition type discriminator | 
**Match** | **string** | &#x60;allItemsFit&#x60;: every cart item has all three sides and fits within the size, in any orientation. &#x60;anyItemExceeds&#x60;: at least one item&#39;s known sides do not fit. An item without dimensions counts as neither. | 
**LengthCm** | **decimal** | Length in cm | 
**WidthCm** | **decimal** | Width in cm | 
**HeightCm** | **decimal** | Height in cm | 
**ShippingPrice** | **decimal** | Shipping price when the condition matches | 
**Currency** | **string** | ISO 4217 currency code | 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

