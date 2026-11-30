# Zippendo.Model.CreateShippingRuleRequest

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Name** | **string** | Shipping rule name | 
**CarrierId** | **string** | Carrier ID | 
**ProductId** | **string** | Product ID from carrier | 
**Services** | **List&lt;string&gt;** | List of selected services | 
**AddressId** | **string** | Sender address ID | 
**ReceivingCountries** | **List&lt;string&gt;** | List of supported country codes | 
**Conditions** | [**List&lt;CreateShippingRuleRequestConditionsInner&gt;**](CreateShippingRuleRequestConditionsInner.md) | Price tiers; when no &#x60;productConditions&#x60; entry matches, the cheapest tier the cart meets prices the rate | 
**InternalName** | **string** | Your own label for the rule in lists and pickers; blank clears it. Checkout shows &#x60;name&#x60;, never this. | [optional] 
**Description** | **string** | Optional description | [optional] 
**Translations** | [**Dictionary&lt;string, CreateShippingRuleRequestTranslationsValue&gt;**](CreateShippingRuleRequestTranslationsValue.md) | Checkout name and description per language; a blank field falls back to the rule&#39;s own text | [optional] 
**Direction** | **string** | Whether this rule is for outbound or inbound (return) shipments | [optional] [default to DirectionEnum.Outbound]
**AdditionalParameters** | [**Dictionary&lt;string, CreateShippingRuleRequestAdditionalParametersValue&gt;**](CreateShippingRuleRequestAdditionalParametersValue.md) | Carrier-specific extra parameters, keyed by the carrier parameter &#x60;key&#x60; from the product&#39;s &#x60;additionalParameters[].key&#x60; (e.g. &#x60;returnFunctionality&#x60;). | [optional] 
**EmailNotification** | **bool** | Send an email notification to the receiver | [optional] [default to false]
**PhoneNotification** | **bool** | Send an SMS notification to the receiver | [optional] [default to false]
**MinWeight** | **decimal** | Minimum required weight in kg | [optional] 
**MaxWeight** | **decimal** | Maximum allowed weight in kg | [optional] 
**MinOrderValue** | **decimal** | Minimum required order value in currency units | [optional] 
**MaxOrderValue** | **decimal** | Maximum allowed order value in currency units | [optional] 
**Availability** | [**List&lt;CreateShippingRuleRequestAvailabilityInner&gt;**](CreateShippingRuleRequestAvailabilityInner.md) | Conditions the cart must all meet for the rate to be offered, in addition to the weight and order value limits. | [optional] 
**ProductConditions** | [**List&lt;CreateShippingRuleRequestProductConditionsInner&gt;**](CreateShippingRuleRequestProductConditionsInner.md) | Price tiers on the products in the cart: SKUs and item sizes. The first one the cart matches prices the rate, ahead of the &#x60;conditions&#x60; tiers; the rate is offered when a tier in either list matches. | [optional] 
**GenerateProformaInvoice** | **bool** | Generate proforma invoice for shipments | [optional] [default to false]
**GenerateCommercialInvoice** | **bool** | Generate commercial invoice for international shipments | [optional] [default to false]
**GeneratePackingList** | **bool** | Generate a packing slip with parcel and item details | [optional] [default to false]
**AutoPrintLabels** | **bool** | Automatically print labels when shipment is sent | [optional] [default to false]
**AutoPrintDocuments** | **bool** | Automatically print documents when shipment is sent | [optional] [default to false]
**AutoPrintTrigger** | **string** | When automatic printing starts: &#x60;ON_BOOKING&#x60; prints as soon as the shipment is sent, &#x60;ON_SCAN&#x60; waits until the packing slip is scanned. | [optional] [default to AutoPrintTriggerEnum.ONBOOKING]
**LabelPrinterId** | **string** | ID of the label printer | [optional] 
**DocumentPrinterId** | **string** | ID of the document printer | [optional] 
**ReturnShippingRuleId** | **string** | ID of the return shipping rule | [optional] 
**AutoCreateReturnShipment** | **bool** | Automatically create and send a return shipment on dispatch | [optional] [default to false]
**BrandId** | **string** | Brand this record is assigned to; null (or omitted outside a brand session) keeps it organization-wide | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

