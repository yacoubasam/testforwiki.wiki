# Get Mollie notifications in test

Things you need to do to enable your testing environments to receive notifications from Mollie.

Whenever there is an update for an order or a payment, Mollie sends a "webhook call" to notify your Gambio shop of the status change. The Mollie for Gambio plugin provides your Gambio shop with a "webhook endpoint" to receive these notifications.

In a live environment, the Mollie for Gambio plugin will automatically make sure your shop can receive notifications. However, if you are in a testing or staging environment, you will need to ask your server administrator to do the following.

-   Make "http\(s\)://\{\{your-domain\}\}/shop.php?do=MollieWebhook" publicly available.

-   Create a white list for the [Mollie IP range](https://help.mollie.com/hc/en-us/articles/213470829).


