# Too much debug info in Mollie log file

How to make searching for error messages and warnings in the Mollie log file easier.

-   You need a REST client such as Postman to send a request to a Mollie API method

-   You need to know your live API key to authorise your method request. You will find your API keys in your Mollie dashboard under **Developers > API keys**.


By default, the Mollie plugin logs as much payment transaction information as possible to help you solve any problems that may arise. This includes debugging information. As your Gambio shop processes payment transactions, the amount of debugging information in the Mollie log file may grow to be so much that you find it difficult to locate specific warnings and error messages. To prevent debugging information being logged so that only warnings and error messages are available in your Mollie log file, follow the steps below.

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

