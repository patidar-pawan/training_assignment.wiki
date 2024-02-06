## Activity 1
* Order Id: HWMDEMO1000
* Order Status: Created
* Order Items: any two products from catalog.
* Order Items Status: Created
* Customer Name: Mark Tailor
* Shipping Address:
> HotWax Media Inc.
> 136 S MAIN ST #A200
> Salt Lake City, UT, USA
> Zip: 84101
* Phone: 877.736.4080
* Email Address: mark.tailor@hotwaxmedia.com
* Shipping Method: UPS Ground
* Billing Method: Credit Card - Visa 4111 1111 1111 1111
* Billing Address:
> HotWax Media Inc.
> 136 S MAIN ST #A200
> Salt Lake City, UT, USA
> Zip: 84101
* Phone: 877.736.4080
```xml
<OrderHeader>
    <orderId>first_order</orderId>
    <orderTypeId>SALES_ORDER</orderTypeId>
    <orderName>personal_order</orderName>
    <salesChannelEnumId>WEB_SALES_CHANNEL</salesChannelEnumId>
    <orderDate>2024-01-31 15:05:00</orderDate>
    <createdDate>2024-01-31 15:35:00</createdDate>
    <productStoreId>9000</productStoreId>
    <currencyUom>USD</currencyUom>
    <statusId>ORDER_CREATED</statusId>
    <createdBy>pawan@11</createdBy>
    <webSiteId>WebStore</webSiteId>
</OrderHeader>
```

Output in order manager 
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/888a8bb1-e58e-4a34-8279-4f3620970357)

### Assign status to order
```xml
<OrderStatus>
    <orderId>first_order</orderId>
    <orderStatusId>8000</orderStatusId>
    <statusId>ORDER_CREATED</statusId>
    <statusUserLogin>pawan@11</statusUserLogin>
</OrderStatus>
```
### Add product to order item
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/a3d9b9ac-89fd-40dd-a4b1-ab91713fd2df)

```xml
<OrderItem>
    <orderId>first_order</orderId>
    <orderItemSeqId>1</orderItemSeqId>
    <orderItemTypeId>WORK_ORDER_ITEM</orderItemTypeId>
    <statusId>ITEM_CREATED</statusId>
    <productId>product121</productId>
    <quantity>1</quantity>
    <unitPrice>12</unitPrice>
</OrderItem>
```

output in order manager
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/938020c4-d3c0-418d-8087-92fcfe77a3b8)
```xml
<OrderItem>
    <orderId>first_order</orderId>
    <orderItemSeqId>1</orderItemSeqId>
    <orderItemTypeId>WORK_ORDER_ITEM</orderItemTypeId>
    <statusId>ITEM_CREATED</statusId>
    <productId>product121</productId>
    <quantity>1</quantity>
    <unitPrice>12</unitPrice>
</OrderItem>
```
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/6fec5c66-49fd-4de5-9eed-77eea3a3f2a8)


### Created party and then person 
```xml
<Party>
    <partyId>Mark_Tailor</partyId>
    <partyTypeId>PERSON</partyTypeId>
    <statusId>PARTY_ENABLED</statusId>
</Party>

<Person>
    <partyId>Mark_Tailor</partyId>
    <firstName>Mark</firstName>
    <lastName>Tailor</lastName>
</Person>
```


## Assign the role to the party 
```xml
<PartyRole>
    <partyId>Mark_Tailor</partyId>
    <roleTypeId>CUSTOMER</roleTypeId>
</PartyRole>

<OrderRole>
    <partyId>Mark_Tailor</partyId>
    <orderId>second_order</orderId>
    <roleTypeId>CUSTOMER</roleTypeId>
</OrderRole>
```

output in order manager 
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/5ea7b55f-3d16-43a5-b8e1-d4eed3cd2c83)

## Contact mech for shipping address and billing address
```xml
<ContactMech>
    <contactMechId>SHIP_ADD</contactMechId>
    <contactMechTypeId>POSTAL_ADDRESS</contactMechTypeId>
</ContactMech>

<PostalAddress>
    <address1>HotWax Media Inc.</address1>
    <address2>136 S MAIN ST #A200 Salt Lake City, UT, USA</address2>
    <contactMechId>SHIP_ADD</contactMechId>
    <countryGeoId>USA</countryGeoId>
    <postalCode>84101</postalCode>
</PostalAddress>

<OrderContactMech>
    <contactMechId>SHIP_ADD</contactMechId>
    <contactMechPurposeTypeId>SHIPPING_LOCATION</contactMechPurposeTypeId>
    <orderId>first_order</orderId>
</OrderContactMech>

<OrderContactMech>
    <contactMechId>SHIP_ADD</contactMechId>
    <contactMechPurposeTypeId>BILLING_LOCATION</contactMechPurposeTypeId>
    <orderId>first_order</orderId>
</OrderContactMech>
```

output in order manager
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/94c507ba-7286-486e-8e29-71dfde979e28)

## Contact mech for shipping address and billing phone number
```xml
<ContactMech>
    <contactMechId>PHONE_NUMBER</contactMechId>
    <contactMechTypeId>TELECOM_NUMBER</contactMechTypeId>
</ContactMech>

<TelecomNumber>
    <areaCode>84101</areaCode>
    <contactMechId>PHONE_NUMBER</contactMechId>
    <contactNumber>8777364080</contactNumber>
</TelecomNumber>

<OrderContactMech>
    <contactMechId>PHONE_NUMBER</contactMechId>
    <contactMechPurposeTypeId>PHONE_BILLING</contactMechPurposeTypeId>
    <orderId>first_order</orderId>
</OrderContactMech>

<OrderContactMech>
    <contactMechId>PHONE_NUMBER</contactMechId>
    <contactMechPurposeTypeId>PHONE_SHIPPING</contactMechPurposeTypeId>
    <orderId>first_order</orderId>
</OrderContactMech>
```

output in order manager
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/cc12cd88-2e6f-4e45-86a6-67fab4e1daf0)

## Contact mech for email address 
```xml
<ContactMech>
    <contactMechId>EMAIL</contactMechId>
    <contactMechTypeId>EMAIL_ADDRESS</contactMechTypeId>
    <infoString>patidarpawan944@gmail.com</infoString>
</ContactMech>

<OrderContactMech>
    <contactMechId>EMAIL</contactMechId>
    <contactMechPurposeTypeId>BILLING_EMAIL</contactMechPurposeTypeId>
    <orderId>first_order</orderId>
</OrderContactMech>
```
output in order manager
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/e69e99ae-be86-4866-8006-819cc43f69dc)

## Added shiping method 
```xml
<OrderItemShipGroup>
    <carrierPartyId>UPS</carrierPartyId>
    <carrierRoleTypeId>CARRIER</carrierRoleTypeId>
    <orderId>first_order</orderId>
    <shipGroupSeqId>1</shipGroupSeqId>
    <shipmentMethodTypeId>GROUND</shipmentMethodTypeId>
</OrderItemShipGroup>
```

output in order manager
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/6a601066-8217-4cbf-ac52-43d050e2b428)

## Added payment method 
```xml
<PaymentMethod>
    <partyId>Mark_Tailor</partyId>
    <paymentMethodId>9015</paymentMethodId>
    <paymentMethodTypeId>CREDIT_CARD</paymentMethodTypeId>
</PaymentMethod>

<OrderPaymentPreference>
    <createdByUserLogin>pawan@11</createdByUserLogin>
    <orderId>first_order</orderId>
    <orderPaymentPreferenceId>10001</orderPaymentPreferenceId>
    <paymentMethodId>9015</paymentMethodId>
    <paymentMethodTypeId>CREDIT_CARD</paymentMethodTypeId>
    <paymentStatus>PAYMENT_SETTLED</paymentStatus>
</OrderPaymentPreference>
<CreditCard>
    <cardNumber>4111 1111 1111 1111</cardNumber>
    <cardType>CCT_VISA</cardType>
  
    
    <firstNameOnCard>Mark</firstNameOnCard>
    <lastNameOnCard>Tailor</lastNameOnCard>
    <paymentMethodId>9015</paymentMethodId>
    <titleOnCard>Mark.Tailor</titleOnCard>
</CreditCard>

```
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/c2934073-d93d-4a17-990c-8e7fccea7dc5)

## Activity 2
Order Id: HWMDEMO1001
Order Status: Approved
Order Items: any two products from catalog.
Order Items Status: Approved
Customer Name: Mark Tailor
Shipping Address:
HotWax Media Inc.
136 S MAIN ST #A200
Salt Lake City, UT,USA
Zip: 84101
Phone: 877.736.4080
Email Address: mark.tailor@hotwaxmedia.com
Shipping Method: UPS Ground
Billing Method: Credit Card - Discover
Billing Address:
HotWax Media Inc.
136 S MAIN ST #A200
Salt Lake City, UT, USA
Zip: 84101
Phone: 877.736.4080
``` xml
</OrderItem>

## Activity 3
Order Id: HWMDEMO1001
Order Status: Cancelled
Order Items: any two products from catalog.
Order Items Status: Cancelled
Customer Name: Mark Tailor
Shipping Address:
HotWax Media Inc.
136 S MAIN ST #A200
Salt Lake City, UT, USA
Zip: 84101
Phone: 877.736.4080
Email Address: mark.tailor@hotwaxmedia.com
Shipping Method: FEDEX Ground
Billing Method: COD
Billing Address:
HotWax Media Inc.
136 S MAIN ST #A200
Salt Lake City, UT, USA
Zip: 84101
Phone: 877.736.4080
### Third order created 
``` xml
```xml
<OrderHeader>
    <orderId>third_order</orderId>
    <orderTypeId>SALES_ORDER</orderTypeId>
    <orderName>personal_order</orderName>
    <salesChannelEnumId>WEB_SALES_CHANNEL</salesChannelEnumId>
    <orderDate>2024-01-31 15:05:00</orderDate>
    <createdDate>2024-01-31 15:35:00</createdDate>
    <productStoreId>9000</productStoreId>
    <currencyUom>USD</currencyUom>
    <statusId>ORDER_CREATED</statusId>
    <createdBy>pawan@11</createdBy>
    <webSiteId>WebStore</webSiteId>
</OrderHeader>
```

Output in order manager 
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/888a8bb1-e58e-4a34-8279-4f3620970357)

### Assign status to order
```xml
<OrderStatus>
    <orderId>third_order</orderId>
    <orderStatusId>8000</orderStatusId>
    <statusId>ORDER_CREATED</statusId>
    <statusUserLogin>pawan@11</statusUserLogin>
</OrderStatus>
```
### Add product to order item
```xml
<OrderItem>
    <orderId>third_order</orderId>
    <orderItemSeqId>1</orderItemSeqId>
    <orderItemTypeId>WORK_ORDER_ITEM</orderItemTypeId>
    <statusId>ITEM_CREATED</statusId>
    <productId>product121</productId>
    <quantity>1</quantity>
    <unitPrice>12</unitPrice>
</OrderItem>
```

output in order manager
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/938020c4-d3c0-418d-8087-92fcfe77a3b8)
```xml
<OrderItem>
    <orderId>third_order</orderId>
    <orderItemSeqId>1</orderItemSeqId>
    <orderItemTypeId>WORK_ORDER_ITEM</orderItemTypeId>
    <statusId>ITEM_CREATED</statusId>
    <productId>product121</productId>
    <quantity>1</quantity>
    <unitPrice>12</unitPrice>
</OrderItem>
```
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/6fec5c66-49fd-4de5-9eed-77eea3a3f2a8)


### Created costomer mark 
```xml
<Party>
    <partyId>Mark_Tailor</partyId>
    <partyTypeId>PERSON</partyTypeId>
    <statusId>PARTY_ENABLED</statusId>
</Party>

<Person>
    <partyId>Mark_Tailor</partyId>
    <firstName>Mark</firstName>
    <lastName>Tailor</lastName>
</Person>
```


## Assign the role to the party 
```xml
<PartyRole>
    <partyId>Mark_Tailor</partyId>
    <roleTypeId>CUSTOMER</roleTypeId>
</PartyRole>

<OrderRole>
    <partyId>Mark_Tailor</partyId>
    <orderId>third_order</orderId>
    <roleTypeId>CUSTOMER</roleTypeId>
</OrderRole>
```

output in order manager 
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/5ea7b55f-3d16-43a5-b8e1-d4eed3cd2c83)

## Contact mech for shipping address and billing address
```xml
<ContactMech>
    <contactMechId>SHIP_ADD</contactMechId>
    <contactMechTypeId>POSTAL_ADDRESS</contactMechTypeId>
</ContactMech>

<PostalAddress>
    <address1>HotWax Media Inc.</address1>
    <address2>136 S MAIN ST #A200 Salt Lake City, UT, USA</address2>
    <contactMechId>SHIP_ADD</contactMechId>
    <countryGeoId>USA</countryGeoId>
    <postalCode>84101</postalCode>
</PostalAddress>

<OrderContactMech>
    <contactMechId>SHIP_ADD</contactMechId>
    <contactMechPurposeTypeId>SHIPPING_LOCATION</contactMechPurposeTypeId>
    <orderId>third_order</orderId>
</OrderContactMech>

<OrderContactMech>
    <contactMechId>SHIP_ADD</contactMechId>
    <contactMechPurposeTypeId>BILLING_LOCATION</contactMechPurposeTypeId>
    <orderId>third_order</orderId>
</OrderContactMech>
```

output in order manager
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/94c507ba-7286-486e-8e29-71dfde979e28)

## Contact mech for shipping address and billing phone number
```xml
<ContactMech>
    <contactMechId>PHONE_NUMBER</contactMechId>
    <contactMechTypeId>TELECOM_NUMBER</contactMechTypeId>
</ContactMech>

<TelecomNumber>
    <areaCode>84101</areaCode>
    <contactMechId>PHONE_NUMBER</contactMechId>
    <contactNumber>8777364080</contactNumber>
</TelecomNumber>

<OrderContactMech>
    <contactMechId>PHONE_NUMBER</contactMechId>
    <contactMechPurposeTypeId>PHONE_BILLING</contactMechPurposeTypeId>
    <orderId>third_order</orderId>
</OrderContactMech>

<OrderContactMech>
    <contactMechId>PHONE_NUMBER</contactMechId>
    <contactMechPurposeTypeId>PHONE_SHIPPING</contactMechPurposeTypeId>
    <orderId>third_order</orderId>
</OrderContactMech>
```

output in order manager
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/cc12cd88-2e6f-4e45-86a6-67fab4e1daf0)

## Contact mech for email address 
```xml
<ContactMech>
    <contactMechId>EMAIL</contactMechId>
    <contactMechTypeId>EMAIL_ADDRESS</contactMechTypeId>
    <infoString>patidarpawan944@gmail.com</infoString>
</ContactMech>

<OrderContactMech>
    <contactMechId>EMAIL</contactMechId>
    <contactMechPurposeTypeId>BILLING_EMAIL</contactMechPurposeTypeId>
    <orderId>third_order</orderId>
</OrderContactMech>
```
output in order manager
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/e69e99ae-be86-4866-8006-819cc43f69dc)

## Added shiping method 
```xml
<OrderItemShipGroup>
    <carrierPartyId>FEDEX</carrierPartyId>
    <carrierRoleTypeId>CARRIER</carrierRoleTypeId>
    <orderId>third_order</orderId>
    <shipGroupSeqId>1</shipGroupSeqId>
    <shipmentMethodTypeId>GROUND</shipmentMethodTypeId>
</OrderItemShipGroup>
```

output in order manager
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/6a601066-8217-4cbf-ac52-43d050e2b428)

## Added payment method 
```xml
<PaymentMethod>
    <partyId>Mark_Tailor</partyId>
    <paymentMethodId>9015</paymentMethodId>
    <paymentMethodTypeId>CREDIT_CARD</paymentMethodTypeId>
</PaymentMethod>

<OrderPaymentPreference>
    <createdByUserLogin>pawan@11</createdByUserLogin>
    <orderId>third_order</orderId>
    <orderPaymentPreferenceId>10001</orderPaymentPreferenceId>
    <paymentMethodId>9015</paymentMethodId>
    <paymentMethodTypeId>CREDIT_CARD</paymentMethodTypeId>
    <paymentStatus>PAYMENT_SETTLED</paymentStatus>
</OrderPaymentPreference>
<CreditCard>
    <cardNumber>4111 1111 1111 1111</cardNumber>
    <cardType>CCT_VISA</cardType>
  
    
    <firstNameOnCard>Mark</firstNameOnCard>
    <lastNameOnCard>Tailor</lastNameOnCard>
    <paymentMethodId>9015</paymentMethodId>
    <titleOnCard>Mark.Tailor</titleOnCard>
</CreditCard>
<OrderHeader>
    <orderId>third_order</orderId>
    <orderTypeId>SALES_ORDER</orderTypeId>
    
    <salesChannelEnumId>WEB_SALES_CHANNEL</salesChannelEnumId>
    <productStoreId>9000</productStoreId>
    <statusId>ORDER_CANCELLED</statusId>
    
</OrderHeader>

<OrderItem>
    <orderId>third_order</orderId>
    <orderItemSeqId>1</orderItemSeqId>
    <statusId>ITEM_CANCELLED</statusId>
   
</OrderItem>

````
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/c2934073-d93d-4a17-990c-8e7fccea7dc5)



## ACTIVITY 4
Order Id: HWMDEMO1001
Order Status: Completed
Order Items: any two products from catalog.
Order Items Status: Completed
Customer Name: Mark Tailor
Shipping Address:
HotWax Media Inc.
307 W 200 S
Suite 4003
Salt Lake City, UT
Zip: 84101
Phone: 888.405.2667
Email Address: mark.tailor@hotwaxmedia.com
Shipping Method: UPS Ground
Billing Method: Credit Card - AMEX
Billing Address:
HotWax Media Inc.
307 W 200 S
Suite 4003
Salt Lake City, UT
Zip: 84101
Phone: 888.405.2667

OrderShipment:

shipmentId: HwmDemo1000
### Completed Order
```xml
```xml
<OrderHeader>
    <orderId>fourth_order</orderId>
    <orderTypeId>SALES_ORDER</orderTypeId>
    <orderName>personal_order</orderName>
    <salesChannelEnumId>WEB_SALES_CHANNEL</salesChannelEnumId>
    <orderDate>2024-01-31 15:05:00</orderDate>
    <createdDate>2024-01-31 15:35:00</createdDate>
    <productStoreId>9000</productStoreId>
    <currencyUom>USD</currencyUom>
    <statusId>ORDER_COMPLETED</statusId>
    <createdBy>pawan@11</createdBy>
    <webSiteId>WebStore</webSiteId>
</OrderHeader>
```

Output in order manager 
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/888a8bb1-e58e-4a34-8279-4f3620970357)

### Assign status to order
```xml
<OrderStatus>
    <orderId>fourth_order</orderId>
    <orderStatusId>8000</orderStatusId>
    <statusId>ORDER_COMPLETED</statusId>
    <statusUserLogin>pawan@11</statusUserLogin>
</OrderStatus>
```
### Add product to order item
```xml
<OrderItem>
    <orderId>fourth_order</orderId>
    <orderItemSeqId>1</orderItemSeqId>
    <orderItemTypeId>WORK_ORDER_ITEM</orderItemTypeId>
    <statusId>ITEM_COMPLETED</statusId>
    <productId>product121</productId>
    <quantity>1</quantity>
    <unitPrice>12</unitPrice>
</OrderItem>
```

output in order manager
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/938020c4-d3c0-418d-8087-92fcfe77a3b8)
```xml
<OrderItem>
    <orderId>fourth_order</orderId>
    <orderItemSeqId>1</orderItemSeqId>
    <orderItemTypeId>WORK_ORDER_ITEM</orderItemTypeId>
    <statusId>ITEM_COMPLETED</statusId>
    <productId>product121</productId>
    <quantity>1</quantity>
    <unitPrice>12</unitPrice>
</OrderItem>
```
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/6fec5c66-49fd-4de5-9eed-77eea3a3f2a8)


### Created party and then person 
```xml
<Party>
    <partyId>Mark_Tailor</partyId>
    <partyTypeId>PERSON</partyTypeId>
    <statusId>PARTY_ENABLED</statusId>
</Party>

<Person>
    <partyId>Mark_Tailor</partyId>
    <firstName>Mark</firstName>
    <lastName>Tailor</lastName>
</Person>
```


## Assign the role to the party 
```xml
<PartyRole>
    <partyId>Mark_Tailor</partyId>
    <roleTypeId>CUSTOMER</roleTypeId>
</PartyRole>

<OrderRole>
    <partyId>Mark_Tailor</partyId>
    <orderId>fourth_order</orderId>
    <roleTypeId>CUSTOMER</roleTypeId>
</OrderRole>
```

output in order manager 
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/5ea7b55f-3d16-43a5-b8e1-d4eed3cd2c83)

## Contact mech for shipping address and billing address
```xml
<ContactMech>
    <contactMechId>SHIP_ADD</contactMechId>
    <contactMechTypeId>POSTAL_ADDRESS</contactMechTypeId>
</ContactMech>

<PostalAddress>
    <address1>HotWax Media Inc.</address1>
    <address2>136 S MAIN ST #A200 Salt Lake City, UT, USA</address2>
    <contactMechId>SHIP_ADD</contactMechId>
    <countryGeoId>USA</countryGeoId>
    <postalCode>84101</postalCode>
</PostalAddress>

<OrderContactMech>
    <contactMechId>SHIP_ADD</contactMechId>
    <contactMechPurposeTypeId>SHIPPING_LOCATION</contactMechPurposeTypeId>
    <orderId>fourth_order</orderId>
</OrderContactMech>

<OrderContactMech>
    <contactMechId>SHIP_ADD</contactMechId>
    <contactMechPurposeTypeId>BILLING_LOCATION</contactMechPurposeTypeId>
    <orderId>fourth_order</orderId>
</OrderContactMech>
```

output in order manager
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/94c507ba-7286-486e-8e29-71dfde979e28)

## Contact mech for shipping address and billing phone number
```xml
<ContactMech>
    <contactMechId>PHONE_NUMBER</contactMechId>
    <contactMechTypeId>TELECOM_NUMBER</contactMechTypeId>
</ContactMech>

<TelecomNumber>
    <areaCode>84101</areaCode>
    <contactMechId>PHONE_NUMBER</contactMechId>
    <contactNumber>8884051667</contactNumber>
</TelecomNumber>

<OrderContactMech>
    <contactMechId>PHONE_NUMBER</contactMechId>
    <contactMechPurposeTypeId>PHONE_BILLING</contactMechPurposeTypeId>
    <orderId>fourth_order</orderId>
</OrderContactMech>

<OrderContactMech>
    <contactMechId>PHONE_NUMBER</contactMechId>
    <contactMechPurposeTypeId>PHONE_SHIPPING</contactMechPurposeTypeId>
    <orderId>fourth_order</orderId>
</OrderContactMech>
```

output in order manager
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/cc12cd88-2e6f-4e45-86a6-67fab4e1daf0)

## Contact mech for email address 
```xml
<ContactMech>
    <contactMechId>EMAIL</contactMechId>
    <contactMechTypeId>EMAIL_ADDRESS</contactMechTypeId>
    <infoString>patidarpawan944@gmail.com</infoString>
</ContactMech>

<OrderContactMech>
    <contactMechId>EMAIL</contactMechId>
    <contactMechPurposeTypeId>BILLING_EMAIL</contactMechPurposeTypeId>
    <orderId>fourth_order</orderId>
</OrderContactMech>
```
output in order manager
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/e69e99ae-be86-4866-8006-819cc43f69dc)

## Added shiping method 
```xml
<OrderItemShipGroup>
    <carrierPartyId>UPS</carrierPartyId>
    <carrierRoleTypeId>CARRIER</carrierRoleTypeId>
    <orderId>fourth_order</orderId>
    <shipGroupSeqId>1</shipGroupSeqId>
    <shipmentMethodTypeId>GROUND</shipmentMethodTypeId>
</OrderItemShipGroup>
```

output in order manager
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/6a601066-8217-4cbf-ac52-43d050e2b428)

## Added payment method 
```xml
<PaymentMethod>
    <partyId>Mark_Tailor</partyId>
    <paymentMethodId>9015</paymentMethodId>
    <paymentMethodTypeId>CREDIT_CARD</paymentMethodTypeId>
</PaymentMethod>

<OrderPaymentPreference>
    <createdByUserLogin>pawan@11</createdByUserLogin>
    <orderId>fourth_order</orderId>
    <orderPaymentPreferenceId>10001</orderPaymentPreferenceId>
    <paymentMethodId>9015</paymentMethodId>
    <paymentMethodTypeId>CREDIT_CARD</paymentMethodTypeId>
    <paymentStatus>PAYMENT_SETTLED</paymentStatus>
</OrderPaymentPreference>
<CreditCard>
    <cardNumber>4111 1111 1111 1111</cardNumber>
    <cardType>CCT_AMERICANEXPRESS</cardType>
  
    
    <firstNameOnCard>Mark</firstNameOnCard>
    <lastNameOnCard>Tailor</lastNameOnCard>
    <paymentMethodId>9015</paymentMethodId>
    <titleOnCard>Mark.Tailor</titleOnCard>
</CreditCard>

````
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/c2934073-d93d-4a17-990c-8e7fccea7dc5)


