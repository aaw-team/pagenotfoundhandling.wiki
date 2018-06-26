# Troubleshooting

## Something went wrong (-> start here <-)

First, go to Extension Manager configuration and enable the option `advanced.debugGetUrlError`. Then go through the following list step-by-step:

1. Call an inexistent page to trigger the 404 case. If you do not see any debug output, there is no 404 page configured (`default404Page`) => configure a `default404Page`.
2. If still no debug output is shown, make sure to add your server's IP to `$GLOBALS['TYPO3_CONF_VARS']['SYS']['devIPmask']`.
3. In the debug output, checkout the `$report` array, there might be a message or some other hint to the problem's source => resolve described errors.
4. From the debug output, copy the value of `$url`, this will be something like `https://example.org/index.php?id={default404Page}&loopPrevention=1`. Try to call this URL with a Browser. **Important:** you MUST NOT be logged in as backend user for this! If the 404 page is not displayed as expected, make the 404 page accessible to the public.
5. Proceed to **403/404 page cannot be fetched** below.

## 403/404 page cannot be fetched

If the 404 page cannot be fetched for some reason, the `basic.defaultTemplateFile` (or `basic.default403TemplateFile`) will be shown as a fallback. This behaviour points to a problem with fetching the 403/404 page.

Log into the server with ssh and test `$url` (from debug output, use `advanced.debugGetUrlError` to enable it) with `wget`, `curl` or any other tool that can make HTTP requests. If you do not receive the expected response, check the error message(s) you might get and resolve the described problem.

### Common problems

* Domain name cannot be resolved => make the DNS for the domain available to the server or add the domain to the server's `/etc/hosts` file.
* Self-signed SSL certificate (mostly in dev or staging environments) => either make the server (NOT your browser!) trust your certificate or simply setup/test the 403/404 page without SSL/TLS. As a last resort, the verification of certificates could be disabled (for the requesting library), which is **strongly discouraged because this is a security problem!** It is too easy to forget such a configuration and stage it to a productive server.
