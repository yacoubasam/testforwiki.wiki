# Mollie log file too big

How to avoid hosting web space problems by reducing the size of your log files.

-   You need a REST client such as Postman to send a request to a Mollie API method

-   You need to know your live API key to authorise your method request. You will find your API keys in your Mollie dashboard under **Developers > API keys**.


By default, the Mollie plugin logs as much payment transaction information as possible to help you solve any problems that may arise. The more payment transactions your Gambio shop processes, the bigger your Mollie log file grows and you may run up against the limits of your hosting web space. To reduce the size of the file, follow the steps below to eliminate debugging information so that only warnings and errors are logged.

1.  Log in to your Gambio dashboard and go to **Toolkit![](4b0e79c0-7de7-11ec-b198-02423243409b.png)> Show logs**.

    You see a URL with the following form in your browser address bar: `https://[domain name]/admin/admin.php?do=Logging`

2.  In the URL, replace `Logging` with `MollieSupport` and press **Enter**.

    You see the contents of the Mollie log file:

    ![](4c9f04d0-7de7-11ec-b198-02423243409b.png)

    Note the value of the `isDebugModeEnabled` key. If this is `true`, you need to change it to `false` by continuing with the steps below. If it is already `false`, then you will not be able to reduce the size of the log file any further; you can stop following this procedure.

3.  Open your REST client and create a POST request to the API method that changes the value of the `isDebugModeEnabled` key to `false`.

    |Parameter|Value|
    |---------|-----|
    |Authorisation type|Bearer token|
    |Token|\[your Mollie API key\]|
    |Request URL|`https://[domain name]/admin/admin.php?do=MollieSupport`|
    |Request body|`{"isDebugModeEnabled"="false"}`|

4.  Send the request.


If you follow steps 1 and 2 above, you see that the value of the `isDebugModeEnabled` key is now `false`.

![](4cf959d0-7de7-11ec-b198-02423243409b.png)

