# Payment methods not visible in Gambio

How to ensure all Mollie payment methods appear in your Gambio dashboard.

You have not enabled the payment methods concerned in your Mollie dashboard.

1.  Make sure the payment methods that you want to offer in your checkout are enabled in the Mollie Dashboard as described in [Enable Mollie payment methods](Enable_Mollie_payment_methods.ditamap).

2.  Trigger a refresh of the Mollie payment methods list.

    1.  Log in to your Gambio dashboard and go to **Modules![](4cf429b0-7de7-11ec-b198-02423243409b.png)> Modules-Center**.

    2.  Select Mollie from the module list and click **Edit**.

    3.  Copy either the live API key or test API key from your Mollie account and paste it into its respective field.

        You'll find the API keys in your Mollie dashboard under **Developers > API keys**.

    4.  Change the setting of the [Test mode](https://github.com/yacoubasam/testforwiki/wiki/gambio-ui-names#topic-7006__ui_toggle_test_mode)toggle: if it's on, toggle it off; if it's off, toggle it on.

    5.  Click **Save changes** and then **Cancel** to return to the **Modules-center**.

    6.  Select **Mollie** from the list, and click **Uninstall**.

    7.  Click **Install**.


The missing payment methods are now visible in the Mollie payment methods list.

