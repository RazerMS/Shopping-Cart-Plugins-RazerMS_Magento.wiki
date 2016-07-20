**Version 1.x**

1. Login as Magento Store Admin and navigate to menu _**`System`**_ > _**`Configuration`**_ > _**`Advanced`**_.

2. Under panel _**`Disabled Module Output`**_, please ensure that _**`Mage_MOLPay`**_ module is on _**`Enable`**_ state.

3. _**`Save`**_ the advance _**`Disabled Module Output`**_.

4. Now, under _**`SALES`**_ menu (at the sidebar), click on the _**`Payment Methods`**_.

5. Under panel _**`MOLPay payment method`**_ . Again, please ensure it's on _**`enable`**_ state. Insert the MOLPay _**`Merchant ID`**_ 
and MOLPay _**`Verify Key`**_ and also change New order status to _**`pending`**_. Then _**`save`**_ the config

5. Login to _**`MOLPay Merchant Admin`**_, navigate to _**`Merchant Profile`**_ page. Scroll down until you see _**`Return URL`**_, _**`Notification URL`**_ and _**`Callback URL`**_. Fill in the value at textbox as below:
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

5. Login to _**`MOLPay Merchant Admin`**_, navigate to _**`Merchant Profile`**_ page. Scroll down until you see _**`Return URL`**_, _**`Notification URL`**_ and _**`Callback URL`**_. Fill in the value at textbox as below:
    * Return URL : http://_**`xxxxxxxxxxxxxx`**_/index.php/molpayseamless/paymentmethod/success/
    * Set enable Return IPN to YES.
    * Notification URL : http://_**`xxxxxxxxxxxxxx`**_/index.php/molpayseamless/paymentmethod/notification/
    * Set enable Notification IPN to YES.
    * Callback URL : http://_**`xxxxxxxxxxxxxx`**_/index.php/molpayseamless/paymentmethod/callback/
    * Set enable Callback IPN to YES.