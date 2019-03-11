**Version 1.x**

1. Login as Magento Store Admin and navigate to menu _**`System`**_ > _**`Configuration`**_ > _**`Advanced`**_.

2. Under panel _**`Disabled Module Output`**_, please ensure that _**`Mage_MOLPay`**_ module is on _**`Enable`**_ state.

3. _**`Save`**_ the advance _**`Disabled Module Output`**_.

4. Now, under _**`SALES`**_ menu (at the sidebar), click on the _**`Payment Methods`**_.

5. Under panel _**`MOLPay payment method`**_ . Again, please ensure it's on _**`enable`**_ state. Insert the MOLPay _**`Merchant ID`**_ 
and MOLPay _**`Verify Key`**_ and also change New order status to _**`pending`**_. Then _**`save`**_ the config

5. Login to _**`MOLPay Merchant Admin`**_, navigate to _**`Transaction`**_ >> _**`Transaction Settings`**_ >> find _**`End Point Setting`**_ . Scroll down until you see _**`Return URL`**_, _**`Notification URL`**_ and _**`Callback URL`**_. Fill in the value at textbox as below:
    * Return URL : http://_**`xxxxxxxxxxxxxx`**_/index.php/molpay/paymentmethod/success/
    * Set enable Return IPN to YES.
    * Notification URL : http://_**`xxxxxxxxxxxxxx`**_/index.php/molpay/paymentmethod/notification/
    * Set enable Notification IPN to YES.
    * Callback URL : http://_**`xxxxxxxxxxxxxx`**_/index.php/molpay/paymentmethod/callback/
    * Set enable Callback IPN to YES.

***

**Version 1.x (Seamless Integration)**

1. Login as Magento Store Admin and navigate to menu _**`System`**_ > _**`Configuration`**_ > _**`Advanced`**_.

2. Under panel _**`Disabled Module Output`**_, please ensure that _**`Mage_MOLPaySeamless`**_ module is on _**`Enable`**_ state.

3. _**`Save`**_ the advance _**`Disabled Module Output`**_.

4. Now, under _**`SALES`**_ menu (at the sidebar), click on the _**`Payment Methods`**_.

5. Under panel _**`MOLPay Seamless Integration`**_ . Again, please ensure it's on _**`enable`**_ state. Insert the MOLPay _**`Merchant ID`**_ 
and MOLPay _**`Verify Key`**_ and also change New order status to _**`pending`**_. Then _**`save`**_ the config

5. Login to _**`MOLPay Merchant Admin`**_, navigate to _**`Transaction`**_ >> _**`Transaction Settings`**_ >> find _**`End Point Setting`**_ . Scroll down until you see _**`Return URL`**_, _**`Notification URL`**_ and _**`Callback URL`**_. Fill in the value at textbox as below:
    * Return URL : http://_**`xxxxxxxxxxxxxx`**_/index.php/molpayseamless/paymentmethod/success/
    * Set enable Return IPN to YES.
    * Notification URL : http://_**`xxxxxxxxxxxxxx`**_/index.php/molpayseamless/paymentmethod/notification/
    * Set enable Notification IPN to YES.
    * Callback URL : http://_**`xxxxxxxxxxxxxx`**_/index.php/molpayseamless/paymentmethod/callback/
    * Set enable Callback IPN to YES.

***

**Version 2.0** 

1. Login as Magento Store Admin and navigate to menu _**`Store`**_ > _**`Configuration`**_.

2. Now access the _**`Sales`**_ > _**`Payment Methods`**_ menu. 

3. Select _**`MOLPay Seamless Integration`**_ and click _**`Configure`**_.

4. Fill in your _**`Merchant ID`**_ and _**`Verify Key`**_.

5. Then _**`Save`**_ to save the setting.

5. Login to _**`MOLPay Merchant Admin`**_, navigate to _**`Transaction`**_ >> _**`Transaction Settings`**_ >> find _**`End Point Setting`**_ . Scroll down until you see _**`Return URL`**_, _**`Notification URL`**_ and _**`Callback URL`**_. Fill in the value at textbox as below:
    * Return URL : http://_**`xxxxxxxxxxxxxx`**_/seamless/
    * Set enable Return IPN to YES.
    * Notification URL : http://_**`xxxxxxxxxxxxxx`**_/seamless/
    * Set enable Notification IPN to YES.
    * Callback URL : http://_**`xxxxxxxxxxxxxx`**_/seamless/
    * Set enable Callback IPN to YES.

***

**Version 2.3.0** 

1. Login as Magento Store Admin and navigate to menu _**`Store`**_ > _**`Configuration`**_.

2. Now access the _**`Sales`**_ > _**`Payment Methods`**_ menu. 

3. Select _**`MOLPay Seamless Integration`**_ and click _**`Configure`**_.

4. For _**`Sandbox Environment`**_, please chose either 'Yes' or 'No'. Please make you have credential for Sandbox Environment. If not, can request from Support Team by email.

6. Fill in your _**`Merchant ID`**_ , _**`Verify Key`**_ and _**`Secret Key`**_

7. Select the channels in _**`Channel Payments`**_ based on channel subscription in your MOLPay account only 

7. Then _**`Save`**_ to save the setting.

5. Login to _**`MOLPay Merchant Admin`**_, navigate to _**`Transaction`**_ >> _**`Transaction Settings`**_ >> find _**`End Point Setting`**_ . Scroll down until you see _**`Return URL`**_, _**`Notification URL`**_ and _**`Callback URL`**_. Fill in the value at textbox as below:
    * Return URL : http://_**`xxxxxxxxxxxxxx`**_/seamless/
    * Set enable Return IPN to YES.
    * Notification URL : http://_**`xxxxxxxxxxxxxx`**_/seamless/
    * Set enable Notification IPN to YES.
    * Callback URL : http://_**`xxxxxxxxxxxxxx`**_/seamless/
    * Set enable Callback IPN to YES.

Below are images when configure the Payment Method Setting on MOLPay Seamless plugin in Admin site:

1- Payment Method > MOLPay Seamless Setting

