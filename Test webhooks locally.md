Test Mollie webhooks locally by using a tunneling app.

Download and install a tunneling app. We recommend using [ngrok](https://ngrok.com).

If you automate important functions of your Gambio shop, such as bookkeeping or stock counting using Mollie webhooks, you will need to test them during development. However, Mollie webhooks only work with public URLs. This means that when you're developing locally \(for example, https://localhost:8000\), you must create a temporary, public URL to tunnel Mollie HTTP traffic to your local host.

**Note:** in principle, your local environment remains public for as long as the tunnel exists. However, tunnelling apps usually provide options for restricting access.

To create a temporary, public URL.

1.  Run a command to overwrite the domain. For example:

    `./ngrok http --host-header=rewrite my-local-gambio-domain:443`

    The app returns a public URL such as `https://123456789.ngrok.io`.

2.  Add the public URL to the Mollie Gambio configuration service \(`Mollie\Gambio\Services\Business\ConfigurationService`\) by modifying its `getDebugUrl` method.

    ```
    /**    * Returns the debug url for your local environment    *    * @return string    */       public function getDebugUrl()    {       return 'https://123456789.ngrok.io';    }
    ```


Your local Gambio shop now receives webhook calls directly after you create an order. In addition, your Mollie dashboard displays the temporary public domain it used for the order's webhook.

