## Activity 1
Create a person by name Mark Tailor.
Assign Customer role to created person.
Change name of the person to Mark K Tailor.
Add email address to customer profile.
Add Billing phone to customer profile.
Add Shipping phone to customer profile.
Add Shipping Address to customer profile.
Add Billing Address to customer profile.
Make billing and shipping address same.
Change the purpose of billing address to General correspondence address.
Delete(Expire) email address and create new.
Delete(Expire) billing address and add new.
Delete(Expire) shipping address and add new.
### Created Order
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
           statusId="ITEM_CREATED"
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
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/c2934073-d93d-4a17-990c-8e7fccea7dc5)

## Activity 2
Create a person by name John Liston.
Assign Customer role to created person.
Change name of the person to John D Liston.
Add email address to customer profile.
Add Billing phone to customer profile.
Add Shipping phone to customer profile.
Add Shipping Address to customer profile.
Add Billing Address to customer profile.
Make billing and shipping address same.
Change the purpose of billing address to General correspondence address.
Delete(Expire) email address and create new.
Delete(Expire) billing address and add new.
Delete(Expire) shipping address and add new.
### Second order approved 
``` xml
<OrderHeader 
         orderId="second_order"
         orderTypeId="SALES_ORDER"
         orderName="personal_order"
         salesChannelEnumId="WEB_SALES_CHANNEL"
         orderDate="2024-01-31 15:05:00"
         createdDate="2024-01-31 15:35:00"
         productStoreId="9000"
         currencyUom="USD"
         statusId="ORDER_APPROVED"
         createdBy="pawan@11"
         webSiteId="WebStore"
/>
```
output in order manager
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/726b1ecd-d344-49b6-8ee0-1ec8f4cd8aec)

### Product added in order item 
``` xml
 <OrderItem  
           orderId="second_order "
           orderItemSeqId="1"
           orderItemTypeId="WORK_ORDER_ITEM"
           statusId="ITEM_APPROED"
           productId="product121"
           quantity="1"
           unitPrice="12"
/>
```
output in order manager
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/d15475d6-840d-463a-b8a7-e23ed4540c8d)
### Product added in order item
``` xml
 <OrderItem 
           orderId="second_order"
           orderItemSeqId="2"
           orderItemTypeId="WORK_ORDER_ITEM"
           statusId="ITEM_APPROVED"
           productId="ppp11"
           quantity="1"
           unitPrice="12"
/>
```
output in order manager
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/b232a4ce-c6a1-4eb3-bee5-8123b5e1b81f)
### Assign Role to the party
```xml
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
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/51d39c02-02ee-4dfc-8f10-539855c5d98f)

### Contact mech for shipping address and billing address
``` xml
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
                orderId="second_order"/> 
                

<OrderContactMech 
                contactMechId="SHIP_ADD" 
                contactMechPurposeTypeId="BILLING_LOCATION" 
                orderId="second_order"/> 
```
output in order manager
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/f9b907fc-3059-4bdd-8738-52fc9ce6956d)
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/2cf05d97-2709-4504-b36f-8f1d19b2ed06)


###  Contact mech for shipping address and billing phone number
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
                orderId="second_order"/> 


<OrderContactMech 
                contactMechId="PHONE_NUMBER" 
                contactMechPurposeTypeId="PHONE_SHIPPING" 
                orderId="second_order"/> 
```
output in order manager
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/bf682937-2e7e-4616-bf97-bc8ef37b2a77)


### Email address of billing location
``` xml
<ContactMech 
            contactMechId="EMAIL" 
            contactMechTypeId="EMAIL_ADDRESS" 
            infoString="patidarpawan944@gmail.com"
/>


<OrderContactMech 
                contactMechId="EMAIL" 
                contactMechPurposeTypeId="BILLING_EMAIL" 
                orderId="second_order"
/> 

``` 
output in order manager
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/6082066a-df67-4fc5-b132-c95de00b4e00)

### shiping method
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
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/1e43a593-a3ae-46a8-8fa8-79c5a17b86c6)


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



<CreditCard cardNumber="4111111111111111" cardType="CCT_DISCOVER" expireDate="03/2029" firstNameOnCard="Mark" lastNameOnCard="Tailor" paymentMethodId="10001"/>


## Activity 3
Create a person by name John Hays.
Assign Customer role to created person.
Change name of the person to John B Hays.
Add email address to customer profile.
Add Billing phone to customer profile.
Add Shipping phone to customer profile.
Add Shipping phone to customer profile.
Add Shipping Address to customer profile.
Add Billing Address to customer profile.
Make billing and shipping address same.
Change the purpose of billing address to General correspondence address.
Create credit cart for this customer.
Add userlogin for the created party in the system.
Assign a security group for accessing partymgr application to the created userLogin.
Check access for created user login to partymgr application.
Delete(Expire) email address and create new.
Delete(Expire) billing address and add new.
Delete(Expire) shipping address and add new.
### Second order created 
``` xml
<OrderHeader 
         orderId="third_order"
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
output in order manager
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/a74a14f5-6cb9-467a-b63c-dd8f0a8cb6a9)
### Product added in order item 
``` xml
 <OrderItem  
           orderId="third_order "
           orderItemSeqId="1"
           orderItemTypeId="WORK_ORDER_ITEM"
           statusId="ITEM_CREATED"
           productId="product121"
           quantity="1"
           unitPrice="12"
/>
```
output in order manager
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/d15475d6-840d-463a-b8a7-e23ed4540c8d)
### Product added in order item
``` xml
 <OrderItem 
           orderId="third_order"
           orderItemSeqId="2"
           orderItemTypeId="WORK_ORDER_ITEM"
           statusId="ITEM_CREATED"
           productId="ppp11"
           quantity="1"
           unitPrice="12"
/>
```
output in order manager
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/b232a4ce-c6a1-4eb3-bee5-8123b5e1b81f)
### Assign Role to the party
```xml
<PartyRole 
          partyId="Mark_Tailor" 
          roleTypeId="CUSTOMER"/> 


<OrderRole 
          partyId="Mark_Tailor" 
          orderId="third_order" 
          roleTypeId="CUSTOMER" 
/>
```
output in order manager
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/51d39c02-02ee-4dfc-8f10-539855c5d98f)

### Contact mech for shipping address and billing address
``` xml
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
                orderId="third_order"/> 
                

<OrderContactMech 
                contactMechId="SHIP_ADD" 
                contactMechPurposeTypeId="BILLING_LOCATION" 
                orderId="third_order"/> 
```
output in order manager
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/f9b907fc-3059-4bdd-8738-52fc9ce6956d)
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/2cf05d97-2709-4504-b36f-8f1d19b2ed06)


###  Contact mech for shipping address and billing phone number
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
                orderId="third_order"/> 


<OrderContactMech 
                contactMechId="PHONE_NUMBER" 
                contactMechPurposeTypeId="PHONE_SHIPPING" 
                orderId="third_order"/> 
```
output in order manager
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/bf682937-2e7e-4616-bf97-bc8ef37b2a77)


### Email address of billing location
``` xml
<ContactMech 
            contactMechId="EMAIL" 
            contactMechTypeId="EMAIL_ADDRESS" 
            infoString="patidarpawan944@gmail.com"
/>


<OrderContactMech 
                contactMechId="EMAIL" 
                contactMechPurposeTypeId="BILLING_EMAIL" 
                orderId="third_order"
/> 

``` 
output in order manager
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/6082066a-df67-4fc5-b132-c95de00b4e00)

### shiping method
``` xml
<OrderItemShipGroup 
            carrierPartyId="FEDEX" 
            carrierRoleTypeId="CARRIER"  
            orderId="first_order" 
            shipGroupSeqId="1" 
            shipmentMethodTypeId="GROUND"
/> 
``` 
output in order manager 
<PaymentMethod 
            partyId="Mark_Tailor" 
            paymentMethodId="9015" 
            paymentMethodTypeId="EXD_COM"
/>


<OrderPaymentPreference 
            createdByUserLogin="pawan@11" 
            orderId="third_order" 
            orderPaymentPreferenceId="10001" 
            paymentMethodId="9015" 
            paymentMethodTypeId="EXD_COM" 
            paymentStatus="PAYMENT_SETTLED"
/> 
<OrderHeader 
         orderId="third_order"
         
         statusId="ORDER_CANCELLED"
/>
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/9e492aec-d909-4220-972e-3ef707e6d1a6)




## ACTIVITY 4
Create a person by name John Hays.
Assign Customer role to created person.
Change name of the person to John B Hays.
Add email address to customer profile.
Add Billing phone to customer profile.
Add Shipping phone to customer profile.
Add Shipping phone to customer profile.
Add Shipping Address to customer profile.
Add Billing Address to customer profile.
Make billing and shipping address same.
Change the purpose of billing address to General correspondence address.
Create credit cart for this customer.
Add userlogin for the created party in the system.
Assign a security group for accessing partymgr application to the created userLogin.
Check access for created user login to partymgr application.
Delete(Expire) email address and create new.
Delete(Expire) billing address and add new.
Delete(Expire) shipping address and add new.
### Completed Order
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
         statusId="ORDER_COMPLETED"
         createdBy="pawan@11"
         webSiteId="WebStore"
/>
```
Output in order manager 
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/b0bcb4ab-32f1-4673-a230-3bbbe1a702c9)
### Add product to order item
``` xml
 <OrderItem  
           orderId="first_order "
           orderItemSeqId="1"
           orderItemTypeId="WORK_ORDER_ITEM"
           statusId="ITEM_COMPLETED"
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
           statusId="ITEM_COMPLETED"
           productId="ppp11"
           quantity="1"
           unitPrice="12"
/>
```
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/6fec5c66-49fd-4de5-9eed-77eea3a3f2a8)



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
![image](https://github.com/patidar-pawan/training_assignment/assets/116065145/c2934073-d93d-4a17-990c-8e7fccea7dc5)



