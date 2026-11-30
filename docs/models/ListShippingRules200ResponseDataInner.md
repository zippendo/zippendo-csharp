# Zippendo.Model.ListShippingRules200ResponseDataInner

## Properties

Name | Type | Description | Notes
------------ | ------------- | ------------- | -------------
**Id** | **string** | Unique shipping rule identifier | 
**Name** | **string** | Shipping rule name | 
**Translations** | [**Dictionary&lt;string, ListShippingRules200ResponseDataInnerTranslationsValue&gt;**](ListShippingRules200ResponseDataInnerTranslationsValue.md) | Checkout name and description per language, keyed by ISO 639-1 language code | 
**CarrierId** | **string** | Carrier ID | 
**ProductId** | **string** | Product ID from carrier | 
**Services** | **List&lt;string&gt;** | List of selected services | 
**AdditionalParameters** | [**Dictionary&lt;string, ListShippingRules200ResponseDataInnerAdditionalParametersValue&gt;**](ListShippingRules200ResponseDataInnerAdditionalParametersValue.md) | Carrier-specific extra parameters, keyed by the carrier parameter &#x60;key&#x60; from the product&#39;s &#x60;additionalParameters[].key&#x60;. | 
**AddressId** | **string** | Sender address ID | 
**ReceivingCountries** | **List&lt;string&gt;** | List of supported country codes | 
**Conditions** | [**List&lt;ListShippingRules200ResponseDataInnerConditionsInner&gt;**](ListShippingRules200ResponseDataInnerConditionsInner.md) | Price tiers; when no &#x60;productConditions&#x60; entry matches, the cheapest tier the cart meets prices the rate | 
**Availability** | [**List&lt;ListShippingRules200ResponseDataInnerAvailabilityInner&gt;**](ListShippingRules200ResponseDataInnerAvailabilityInner.md) | Conditions the cart must all meet for the rate to be offered, in addition to the weight and order value limits. | 
**ProductConditions** | [**List&lt;ListShippingRules200ResponseDataInnerProductConditionsInner&gt;**](ListShippingRules200ResponseDataInnerProductConditionsInner.md) | Price tiers on the products in the cart: SKUs and item sizes. The first one the cart matches prices the rate, ahead of the &#x60;conditions&#x60; tiers; the rate is offered when a tier in either list matches. | 
**AutoPrintTrigger** | **string** | When automatic printing starts: &#x60;ON_BOOKING&#x60; prints as soon as the shipment is sent, &#x60;ON_SCAN&#x60; waits until the packing slip is scanned. | 
**OrgId** | **string** | Owning organization ID | 
**CreatedAt** | **string** | Creation timestamp (ISO 8601) | 
**UpdatedAt** | **string** | Last update timestamp (ISO 8601) | 
**Carrier** | [**ListShippingRules200ResponseDataInnerCarrier**](ListShippingRules200ResponseDataInnerCarrier.md) |  | 
**Address** | [**ListAddresses200ResponseDataInner**](ListAddresses200ResponseDataInner.md) |  | 
**InternalName** | **string** | Your own label for the rule in lists and pickers. Checkout shows &#x60;name&#x60;, never this. | 
**Description** | **string** | Optional description | 
**Direction** | **string** | Whether this rule is for outbound or inbound (return) shipments | [default to DirectionEnum.Outbound]
**EmailNotification** | **bool** | Send an email notification to the receiver | [default to false]
**PhoneNotification** | **bool** | Send an SMS notification to the receiver | [default to false]
**MinWeight** | **decimal** | Minimum required weight in kg. Orders below this are excluded from the rule. | 
**MaxWeight** | **decimal** | Maximum allowed weight in kg. Orders exceeding this are excluded from the rule. | 
**MinOrderValue** | **decimal** | Minimum required order value in currency units. Orders below this are excluded from the rule. | 
**MaxOrderValue** | **decimal** | Maximum allowed order value in currency units. Orders exceeding this are excluded from the rule. | 
**GenerateProformaInvoice** | **bool** | Generate proforma invoice for shipments | [default to false]
**GenerateCommercialInvoice** | **bool** | Generate commercial invoice for international shipments | [default to false]
**GeneratePackingList** | **bool** | Generate a packing slip with parcel and item details | [default to false]
**AutoPrintLabels** | **bool** | Automatically print labels when shipment is sent | [default to false]
**AutoPrintDocuments** | **bool** | Automatically print documents when shipment is sent | [default to false]
**LabelPrinterId** | **string** | ID of the label printer | 
**DocumentPrinterId** | **string** | ID of the document printer | 
**ReturnShippingRuleId** | **string** | ID of the return shipping rule | 
**AutoCreateReturnShipment** | **bool** | Automatically create and send a return shipment on dispatch | [default to false]
**BrandId** | **string** | Brand this record belongs to, or null when it is organization-wide | 
**LabelPrinter** | [**ListShippingRules200ResponseDataInnerLabelPrinter**](ListShippingRules200ResponseDataInnerLabelPrinter.md) |  | [optional] 
**DocumentPrinter** | [**ListShippingRules200ResponseDataInnerLabelPrinter**](ListShippingRules200ResponseDataInnerLabelPrinter.md) |  | [optional] 
**ReturnShippingRule** | [**ListShippingRules200ResponseDataInnerReturnShippingRule**](ListShippingRules200ResponseDataInnerReturnShippingRule.md) |  | [optional] 

[[Back to Model list]](../../README.md#documentation-for-models) [[Back to API list]](../../README.md#documentation-for-api-endpoints) [[Back to README]](../../README.md)

