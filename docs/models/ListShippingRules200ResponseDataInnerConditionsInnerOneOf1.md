# Zippendo.Model.ListShippingRules200ResponseDataInnerConditionsInnerOneOf1

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | Condition type discriminator | 
**Operator** | **string** | Comparison operator | 
**Value** | **decimal** | Price value to compare against | 
**ShippingPrice** | **decimal** | Shipping price when condition matches | 
**Currency** | **string** | ISO 4217 currency code | 
**PriceType** | **string** | Which cart value the condition compares. &#x60;subtotal&#x60; is the sum of item price × quantity; &#x60;total&#x60; is the &#x60;totalPriceCents&#x60; sent to the shipping quote endpoint, or the subtotal when it is not sent. Checkout rates compare both against the order value the webshop sends. | [default to PriceTypeEnum.Total]

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

