## Created Order
```xml
<OrderHeader 
         orderId="first_order"
         orderTypeId="SALES_ORDER"
         orderName="personal_order"
         salesChannelEnumId="WEB_SALES_CHANNEL"
         orderDate="2024-01-31 15:05:00"
         createdDate="2024-01-31 15:35:00"
         productStoreId="9000"
         currencyUom="USD"
         statusId="ORDER_CREATED"
         createdBy="pawan@11"
         webSiteId="WebStore"
/>
```
Output in order manager 
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/888a8bb1-e58e-4a34-8279-4f3620970357)

### Add product to order item
``` xml
 <OrderItem  
           orderId="first_order "
           orderItemSeqId="1"
           orderItemTypeId="WORK_ORDER_ITEM"
           statusId="ITEM_CANCELLED"
           productId="product121"
           quantity="1"
           unitPrice="12"
/>
```
output in order manager
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/938020c4-d3c0-418d-8087-92fcfe77a3b8)
``` XML
 <OrderItem 
           orderId="first_order"
           orderItemSeqId="2"
           orderItemTypeId="WORK_ORDER_ITEM"
           statusId="ITEM_CREATED"
           productId="ppp11"
           quantity="1"
           unitPrice="12"
/>
```
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/6fec5c66-49fd-4de5-9eed-77eea3a3f2a8)


## Created party and then person 
``` xml
<Party 
          partyId="Mark_Tailor" 
          partyTypeId="PERSON" 
         statusId="PARTY_ENABLED"
/>


 <Person 
        partyId="Mark_Tailor"
        firstName="Mark" 
        lastName=" Tailor" 
 /> 
 ```


## Assign the role to the party 
``` xml
    
<PartyRole 
          partyId="Mark_Tailor" 
          roleTypeId="CUSTOMER"/> 


<OrderRole 
          partyId="Mark_Tailor" 
          orderId="second_order" 
          roleTypeId="CUSTOMER" 
/>
```
output in order manager 
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/5ea7b55f-3d16-43a5-b8e1-d4eed3cd2c83)

## Contact mech for shipping address and billing address
```
<ContactMech 
          contactMechId="SHIP_ADD"
          contactMechTypeId="POSTAL_ADDRESS" 
/> 


 <PostalAddress 
               address1="HotWax Media Inc." 
               address2=" 136 S MAIN ST #A200 Salt Lake City, UT, USA"  
               contactMechId="SHIP_ADD" 
               countryGeoId="USA" 
               postalCode="84101"
/>  
<OrderContactMech 
                contactMechId="SHIP_ADD" 
                contactMechPurposeTypeId="SHIPPING_LOCATION" 
                orderId="first_order"/> 
                

<OrderContactMech 
                contactMechId="SHIP_ADD" 
                contactMechPurposeTypeId="BILLING_LOCATION" 
                orderId="first_order"/> 

```
output in order manager
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/94c507ba-7286-486e-8e29-71dfde979e28)

## Contact mech for shipping address and billing phone number
``` xml
<ContactMech
                contactMechId="PHONE_NUMBER" 
                contactMechTypeId="TELECOM_NUMBER" 
/>  


<TelecomNumber 
            areaCode="84101" 
            contactMechId="PHONE_NUMBER" 
            contactNumber=" 8777364080"
/> 

<OrderContactMech 
                contactMechId="PHONE_NUMBER" 
                contactMechPurposeTypeId="PHONE_BILLING" 
                orderId="first_order"/> 


<OrderContactMech 
                contactMechId="PHONE_NUMBER" 
                contactMechPurposeTypeId="PHONE_SHIPPING" 
                orderId="first_order"/> 

```
output in order manager
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/cc12cd88-2e6f-4e45-86a6-67fab4e1daf0)

## Contact mech for email address 
``` xml

<ContactMech 
            contactMechId="EMAIL" 
            contactMechTypeId="EMAIL_ADDRESS" 
            infoString="patidarpawan944@gmail.com"
/>


<OrderContactMech 
                contactMechId="EMAIL" 
                contactMechPurposeTypeId="BILLING_EMAIL" 
                orderId="first_order"
/> 
```
output in order manager
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/e69e99ae-be86-4866-8006-819cc43f69dc)

## Added shiping method 
``` xml
<OrderItemShipGroup 
            carrierPartyId="UPS" 
            carrierRoleTypeId="CARRIER"  
            orderId="first_order" 
            shipGroupSeqId="1" 
            shipmentMethodTypeId="GROUND"
/> 
```
output in order manager
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/6a601066-8217-4cbf-ac52-43d050e2b428)

## Added payment method 
``` xml 

<PaymentMethod 
            partyId="Mark_Tailor" 
            paymentMethodId="9015" 
            paymentMethodTypeId="CREDIT_CARD"
/>


<OrderPaymentPreference 
            createdByUserLogin="pawan@11" 
            orderId="first_order" 
            orderPaymentPreferenceId="10001" 
            paymentMethodId="9015" 
            paymentMethodTypeId="CREDIT_CARD" 
            paymentStatus="PAYMENT_SETTLED"
/> 
```





