# Set up API keys

To be able to use Mollie payment methods, you need to connect your Gambio shop with Mollie using the API keys that Mollie provides.

If you haven't already done so, create a Mollie account on the [Mollie sign-up page](https://www.mollie.com/dashboard/signup), and install Mollie in your Gambio shop.

Mollie provides you with a set of [API keys](https://help.mollie.com/hc/en-us/articles/360023732273-What-is-an-API-key-), a test API key and a live API key, which it uses to identify and authenticate payment requests coming from your Gambio shop. The API keys are located in your [Mollie dashboard](https://www.mollie.com/dashboard/login?lang=en) under **Developers > API keys**.

-   **Test API key**: use this key to test your Mollie payment methods using simulated payment transactions. Simulated transactions include an intervening Gambio shop page, which your customers won't see, that enables you to test various payment statuses such as **paid**, **canceled** or **expired**. This key will be immediately available once you have created your account.

-   **Live API key**: use this key for real payment transactions by your customers, to which the fees quoted on the [Mollie pricing page](https://www.mollie.com/en/pricing/) will be applied. This key will only be available once Mollie has approved your account.


To connect with Mollie, follow the steps below.

1.  Log in to your Gambio dashboard and go to **Modules![](4cf429b0-7de7-11ec-b198-02423243409b.png)> Modules-Center**.

2.  Select Mollie from the module list and click **Edit**.

3.  Paste your API keys into their respective fields.

4.  [Enable or disable test mode as appropriate.](https://github.com/yacoubasam/testforwiki/wiki/test-mollie-end-to-end)

5.  Click **Verify token** to confirm that your API keys work.

6.  If your API keys work, click **Save changes**.


Your are now connected with Mollie and can use Mollie payment methods in your Gambio shop.

**Read more**  

[What is an API key?](https://help.mollie.com/hc/en-us/articles/360023732273-What-is-an-API-key-)

