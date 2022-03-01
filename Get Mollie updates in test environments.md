Enable your testing environments to receive notifications from Mollie.

Whenever there is an order or payment update, Mollie sends a "webhook call" to notify your Gambio shop of the change. To receive these updates in a live environment, you don't have to do anything extra; Mollie sets everything up for you.

To receive them in a testing or staging environment, your server administrator must do the following:

-   Make the following URL publicly available: `http(s)://{{your-domain}}/shop.php?do=MollieWebhook`

-   Create a white list for the [Mollie IP range](https://help.mollie.com/hc/en-us/articles/213470829).


