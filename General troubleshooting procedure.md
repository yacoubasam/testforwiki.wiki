This general troubleshooting procedure is a good first step in solving problems when running Mollie Payments for Gambio.

Problems running Mollie Payments for Gambio often result from incorrect configuration of the various parameters that control its behaviour. The following steps address most of the issues that we see occurring in practice and are a good place to start troubleshooting.

1.  **Verify that your API keys are working**
    For your maximum security, API calls from your Gambio shop to Mollie are authenticated and authorised through API keys. Mollie uses two keys for this purpose, a live API key and a test API key.

    1.  Log in to your Gambio dashboard and go to **Modules<img src="4cf429b0-7de7-11ec-b198-02423243409b.png" width="20px"/>> Modules-Center**.
    2.  Select Mollie from the module list and click **Edit**.
    3.  Click **Verify token**.
    If you see "A connection was successfully established" for each key, your API keys are working properly.

2.  **Make sure payment methods are enabled in your Mollie account**
    Although you may have activated Mollie payment methods in your Gambio shop, they won't work unless they are enabled in your Mollie account as well.

    1.  Log in to your Gambio dashboard and go to **Modules<img src="4cf429b0-7de7-11ec-b198-02423243409b.png" width="20px"/>> Modules-Center**.
    2.  Select Mollie from the module list and click **Edit**.
    3.  Scroll down to the **Payment methods** section and check the value in the **Mollie status** column of the payment method list.
    4.  If you see **Disabled**, log in to your Mollie Dashboard, and go to **Settings > Website profiles > Payment methods**.
    5.  Switch on the toggles next to the payment methods you want to enable in your Gambio shop.
3.  **Make sure payment methods are activated in your Gambio shop**
    1.  Log in to your Gambio dashboard and go to **Modules<img src="4cf429b0-7de7-11ec-b198-02423243409b.png" width="20px"/>> Modules-Center**.
    2.  Select Mollie from the module list and click **Edit**.
    3.  Scroll down to the **Payment methods** section and check the value in the **Gambio status** column of the payment method list.
    4.  If you see **Inactive** here, click **Configure** next to the payment method and then **Edit**.
    5.  Scroll down to the **Enable payment method** toggle, switch it on, and click **Update**.
4.  **Verify that payment amounts are within bank limits**
    To cover costs or reduce risk, banks impose minimum and maximum limits on the amounts that can be paid with certain payment methods. Read our [Payment method limits](https://help.mollie.com/hc/en-us/articles/115000667365-What-is-the-minimum-and-maximum-amount-per-payment-method-) support article to see which limits Mollie applies.

5.  **Examine Mollie payment notifications**
    If a payment transaction fails, Mollie sends the reason for failure to your Gambio shop.

    1.  Log in to your Gambio dashboard and go to **Modules<img src="4cf429b0-7de7-11ec-b198-02423243409b.png" width="20px"/>> Modules-Center**.
    2.  Select Mollie from the module list and click **Edit**.
    3.  Scroll down to the **Notifications** section and examine the information you see in the **Details** column of the order concerned.
6.  **Examine Gambio log files**
    Gambio log files record every action and event that take place in your Gambio shop. The logs provide information on what might have gone wrong, and are sometimes requested by our [Customer Success team](https://www.mollie.com/uk/contact/merchants) for analysis. There are three different logs available: "admin", "php-error-handler", and "mollie".

    1.  The "mollie" log provides event details specific to Mollie Payments for Gambio. To access the log, open your FTP client and go to the log files in your Gambio installation folder: `<path_to_gambio_installation>/logfiles`.
    2.  The "admin" and "php-error-handler" logs contain general events and errors in your Gambio shop. To consult these logs, go toyour Gambio dashboard > **Toolkit<img src="4b0e79c0-7de7-11ec-b198-02423243409b.png" width="20px"/>> Show logs**.

The above steps should have helped you to locate the source of the problems you are experiencing. If not, consult our more specialised troubleshooting articles, or contact our [Customer Success team](https://www.mollie.com/uk/contact/merchants).

