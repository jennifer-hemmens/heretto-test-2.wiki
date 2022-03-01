Reduce the size of your Mollie log file to avoid hosting space issues.

-   Download a REST client such as Postman to send requests to Mollie APIs.
-   Retrieve your live API key from your Mollie Dashboard under **Developers > API keys**.


By default, the Mollie plugin logs as much payment transaction information as possible to help you solve any problems that may arise. The more payment transactions your Gambio shop processes, the bigger your Mollie log file grows. As a result, you may run up against the limits of your hosting web space. To reduce the size of the file, follow the steps below to eliminate debugging information so that only warnings and errors are logged.

1.  Log in to your Gambio dashboard and go to **Toolkit![](2a443940-5386-11ec-af65-02426ae7396c.png)> Show logs**.

    A URL with the following format appears in your browser address bar: `https://[domain name]/admin/admin.php?do=Logging`

2.  In the URL, replace `Logging` with `MollieSupport` and press **Enter**.

    You see the contents of the Mollie log file:

    ![](ed923400-6309-11ec-894a-0242600059f2.png)

    If `isDebugModeEnabled` is `true`, continue the steps below to change its value and reduce the size of your log files. Otherwise, the Mollie plugin already only logs errors and warning messages.

3.  Open your REST client and create a POST request to the API method that changes the value of the `isDebugModeEnabled` key to `false`.

    |Parameter|Value|
    |---------|-----|
    |Authorisation type|Bearer token|
    |Token|\[your Mollie API key\]|
    |Request URL|`https://[domain name]/admin/admin.php?do=MollieSupport`|
    |Request body|`{"isDebugModeEnabled"="false"}`|

4.  Repeat steps 1 and 2 above to confirm that the value of the `isDebugModeEnabled` key is now `false`.


The Mollie plugin now only logs error and warning messages, resulting in smaller log files.

![](6f73a1e0-6308-11ec-894a-0242600059f2.png)

