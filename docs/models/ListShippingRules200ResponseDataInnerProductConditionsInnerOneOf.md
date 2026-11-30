# Zippendo.Model.ListShippingRules200ResponseDataInnerProductConditionsInnerOneOf

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Type** | **string** | Condition type discriminator | 
**Match** | **string** | &#x60;containsAny&#x60;: at least one cart item matches a listed SKU. &#x60;containsAll&#x60;: every listed SKU is in the cart. &#x60;containsNone&#x60;: no cart item matches a listed SKU. &#x60;containsOnly&#x60;: every cart item matches a listed SKU. | 
**Skus** | **List&lt;string&gt;** | The SKUs the condition looks for | 
**ShippingPrice** | **decimal** | Shipping price when the condition matches | 
**Currency** | **string** | ISO 4217 currency code | 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

