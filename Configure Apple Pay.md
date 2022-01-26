# Configure Apple Pay

Display Apple Pay on your checkout page, and control how it looks and behaves in your Gambio shop.

To configure the settings of your Mollie Apple Pay payment method, follow the steps below.

1.  Log in to your Gambio shop and go to **Modules![](4cf429b0-7de7-11ec-b198-02423243409b.png)> Modules-Center**

2.  Select Mollie from the list of modules and click **Edit**.

3.  Scroll down to Apple Pay and click **Configure**.

4.  Click **Edit** and configure your settings.

    ![](4b157ea0-7de7-11ec-b198-02423243409b.png)

    |Setting|Default value|Description|
    |:------|:-----------:|:----------|
    |**Logo**|Default logo imported from Mollie|Upload the image to be displayed as the payment method logo on your checkout page.|
    |**Checkout name**|—|Specify the payment method name to be displayed on your checkout page.|
    |**Checkout description**|—|Specify additional information to be displayed for the payment method on your checkout page.|
    |**API method**|Payments API|Specify the Mollie API to be used for handling transactions in your web shop:    -   [Payments API](https://docs.mollie.com/reference/v2/payments-api/overview)    -   [Orders API](https://docs.mollie.com/reference/v2/orders-api/overview)**Note:** Klarna payment methods only support the Orders API.|
    |**Allow payment to specific countries**|All countries supported|Select the countries to be supported by the **API method**.|
    |**Days to expire**|28|Specify the length of the order expiry period.**Note:** This setting is only available when you use the Orders API.|
    |**Transaction description**|—|Specify the value to be displayed in the payment details description of a transaction listed on the **Transactions > Payments** page of your Mollie dashboard. The following variables are available:    -   \{orderNumber\}    -   \{storeName\}    -   \{customerFirstname\}    -   \{customerLastname\}    -   \{customerCompany\}    -   \{cartNumber\}.**Note:** This setting is only available when you use the Payments API.|
    |**Alias for orders overview**|—|Specify an alias that will be shown in the **Product** column the **Orders** overview page of your Gambio dashboard.|
    |**Surcharge**|0|Specify an additional charge for a payment transaction in the default currency. If this field is left empty, no surcharge will be added.|
    |**Sort order of display in checkout**|0|The lowest value is displayed first on your checkout page. The default sort order is the order in which payment methods are displayed in your Mollie dashboard.|

5.  If Apple Pay isn't already activated, activate it using the **Enable payment method** toggle.

6.  Click **Update** to save your settings.

    ![](4c92f6e0-7de7-11ec-b198-02423243409b.png)


You now offer Mollie Apple Pay as a payment method on the checkout page of your Gambio shop.

