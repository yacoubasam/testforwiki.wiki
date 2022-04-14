How to fix Mollie payment status not being updated in your Gambio shop.

When the status of an order or payment changes, Mollie sends notification to your website using a "webhook call". If the status of the order or payment in your shop is not updated, either your website was unable to process the notification, or the webhook call failed.

To find out why a status wasn't updated, try the following steps:

1.  Verify that you have entered the correct API keys in your shop.
    Your shop's Mollie API keys are located in your Gambio dashboard on the Mollie settings page \(**Modules<img src="4cf429b0-7de7-11ec-b198-02423243409b.png" width="20px"/>> Modules-Center > Mollie**\). Make sure they are the same as the API keys located in your Mollie dashboard under **Developers > API keys**.

2.  Verify that your website is *not* running in maintenance mode.
    Mollie cannot access your website when it is running in maintenance mode. To make sure your shop is not in maintenance mode, follow the steps below.

    1.  Log in to your Gambio dashboard and go to **Content <img src="4b3c4080-7de7-11ec-b198-02423243409b.png" width="20px"/>> Shop Online/Offline**.
    2.  Switch on the **Actual shopstatus** toggle.
    3.  Click **Save**.
3.  Verify that the webhook call succeeded.
    1.  Log in to your Mollie dashboard.
    2.  Click Orders in the left navigation bar to go to the Orders page.
    3.  Click the order concerned.
    4.  Check the status of the webhook call.
    5.  If the call was unsuccessful, contact our [Customer Success team](https://www.mollie.com/uk/contact/merchants).
4.  Verify that your shop could process the notification.
    If your shop successfully received a notification from Mollie but could not process it, it will display the reason in your Gambio dashboard in the Notifications section at the bottom of the Mollie settings page \(**Modules<img src="4cf429b0-7de7-11ec-b198-02423243409b.png" width="20px"/>> Modules-Center > Mollie**\). If this doesn't help you solve the problem, contact our [Customer Success team](https://www.mollie.com/uk/contact/merchants).


