Fix Mollie payment statuses not updating in your Gambio shop.

Mollie uses webhook calls to notify your Gambio shop of changes to an order or payment status. Sometimes your website is unable to process the notification or the webhook call fails.

To find out why a status update failed, try the following steps.

1.  Verify that the API keys in your shop are correct.

    Check whether the API keys in your Gambio dashboard under **Modules![](2a3e1ec0-5386-11ec-af65-02426ae7396c.png)> Modules-Center > Mollie** match the keys in your Mollie dashboard under **Developers > API keys**.

2.  Verify that your website is live.

    Mollie cannot access your website when it is running in maintenance mode. To make sure your shop is not in maintenance mode, follow the steps below.

    1.  Log in to your Gambio dashboard and go to **Content ![](1294c860-7540-11ec-894a-0242600059f2.png)> Shop Online/Offline**.

    2.  Switch on the **Actual shopstatus** toggle.

    3.  Click **Save**.

3.  Verify that your shop processed the notification.

    Your Gambio dashboard tells you why it was unable to process a Mollie notification under **Modules![](2a3e1ec0-5386-11ec-af65-02426ae7396c.png)> Modules-Center > Mollie**.

4.  Verify that the webhook call worked.

    1.  Log in to your Mollie dashboard.

    2.  Click **Orders** in the left navigation bar to go to the **Orders** page.

    3.  Click the order.

    4.  Check the webhook call status.

    5.  If the call was unsuccessful, contact our [customer success team](https://www.mollie.com/uk/contact/merchants).


Your shop now receives status updates from Mollie again. Otherwise, contact our [customer success team](https://www.mollie.com/uk/contact/merchants).

