# In-person Payments and Admin Migration

[← Previous: Email Alerts and Pay by Link](Email-Alerts-and-Pay-by-Link) · [Home](Home) · [Next: End User Guide →](End-User-Guide)

## Setup In-person Payments

### Before you begin

1. Install the NetSuite Chargeback Workflow Bundle, and the Adyen SuiteApp.
2. Make sure that your local network allows your POS app and payment terminal to connect to a network. For more information, refer to our point-of-sale network recommendations.

<table>
<tr>
<td width="40"><img src="assets/page-044-image-036.png" alt="Information" width="24"></td>
<td><strong>Note:</strong> Our SCIS integration supports the following payment terminals: e280, e285, M400, P400 Plus, V400c, and V400m.</td>
</tr>
</table>

You can setup POS by following below steps:

1. Set up your Adyen Customer Area: We recommend creating a separate Adyen Merchant account for your POS processing and payment processing profile in NetSuite. If you operate multiple physical stores, you can link these to one merchant account, using the ‘storeID’ to identify the individual store location. To successfully set up your Adyen Customer Area, ensure to set up API credentials.

2. [Setup your NetSuite Customer Account](#set-up-your-netsuite-customer-account)
3. [Setup Webhooks](Admin-Setup#setup-webhooks)
4. [Enter the postback URL in the Terminal API settings](#enter-the-postback-url-in-the-terminal-api-settings)

### Set up your NetSuite Customer Account

To set up POS processing in NetSuite:

1. [Enable Shipping Routes](#enable-shipping-routes).
2. [Create a SCIS payment method instance](#create-a-scis-payment-method-instance).
3. [Create a payment processing profile](#create-a-payment-processing-profile).
4. [Set up device IDs](#set-up-device-ids).

#### Enable Shipping Routes

To set up multiple shipping routes for processing POS payments:

1. Log in to your NetSuite Customer Center.
2. Go to Setup > Company > Enable Features > Transactions.
3. Select Shipping & Receiving and enable MULTIPLE SHIPPING ROUTES.

#### Create a SCIS Payment Method Instance

To set up a separate payment method instance for the SCIS bundle:

1. In your NetSuite account, go to Setup > Accounting > Accounting Lists > New.
2. Select Payment method.

![Instructional screenshot from source page 45](assets/page-045-image-037.png)

3. Set TYPE to EMV.
4. Select the DISPLAY IN WEBSITE checkbox.
5. Go to Commerce > InStore > Payment Methods > New.

![Instructional screenshot from source page 45](assets/page-045-image-038.png)

6. Select the Payment method you created above.
7. Fill all necessary fields
8. Click Save

#### Create a Payment Processing Profile

Your POS implementation needs its own payment processing profile. To create a payment processing profile:

1. In your NetSuite Customer Center, go to Setup > Accounting > Payment Processing

Profiles > New.
2. In the Name column, find Adyen and select Add Profile. This opens a page for editing the new profile. Fill out the following fields:

Field Description

Website Select the SCIS website.

Name A unique name for this profile.

Subsidiary The NetSuite Subsidiary for this profile.

Settlement currency

The currency in which Adyen should pay out to your bank account.

The currencies that Adyen will process for this profile.

Charge currency

Settlement Bank Account

The bank account that receives the payouts from Adyen.

Test mode Use Adyen test endpoints. If selected, this overrides the endpoint that you enter in the PRODUCTION ENDPOINT DOMAIN PREFIX below.

Inactive Disable this payment processing profile.

1. In the Authentication Credentials section, enter the username and basic authentication password that you set up in your Adyen Customer Area in Step 1.

1. In the Adyen SuitePayment Main Config section, fill out the following fields:

Field Description

Merchant Account ID The name of your Adyen merchant account for which the POS payments will be processed.

Production Endpoint Domain Prefix

The live URL prefix from your Customer Area > Account> API URLs > Point of Sale. Example: 🔴 **EXTERNAL URL - not linked:** `https://pos-payment-test`. This field is not used when you check the TEST MODE above.

Select: POS

Shopper Interaction Override

5. In the Payment Information section, select Adyen EMV.
6. In the Gateway Request Types section, check AUTHORIZATIONS, CAPTURES, SALES, and

REFUNDS.

#### Set up device IDs

Every payment terminal that you are using with Adyen needs to be registered in NetSuite:

1. In your NetSuite Customer Center, search for SCIS payment devices.
2. Select New SCIS Payment Device.
3. In the DEVICE ID field, enter the unique terminal ID of your Adyen payment terminal.

You can find this in the Adyen Customer Area, under Point-of-sale >Terminals. ! The unique terminal ID = [Device model]-[Serial number], for example: P400Plus-123456789.

1. You can also find the serial number on the terminal itself: select 5 on the terminal, and then select Confirm . This opens the quick info menu, and shows the serial number.

5. Under SUPPORTED PAYMENT METHOD, select Adyen EMV.
6. Select Save at the top-left corner of the page.

### Enter the postback URL in the Terminal API settings

1. Log in to your Adyen Customer Area, and switch to your POS merchant account.
2. Go to In-person Payments > Terminal settings > Integrations.
3. In the Terminal API section, select Decrypted.
4. Under Event URLs, select Add new.
5. Select the pencil icon next to the field that appears.

The Add URL dialog opens.
6. Enter the details:

- URL: This URL will be copied from the Postback URL of NetSuite Payment

Processing Profile Example: ["https:\/\/system.netsuite.com\/payments\/postback?compid=TSTDRV1919617& nlm ..."]
- Public: select this option if the specified URL is on a public network.
- Local: select this option if the specified URL is on a Local Area Network.
7. Select Add URL.
8. Select Save.
9. Contact our POS Support team to toggle the Enable Websockets feature. 10.Ensure that Terminal Settings are set for each device.

## Steps for Migration from SuiteBundle to SuiteApp

This section provides key information for Merchants who have both the SuiteBundle and SuiteApp installed and are migrating from SuiteBundle to SuiteApp. After installing the SuiteApp, ensure it is properly configured by following the steps outlined below.

1. [Set up Payment Processing Profile](Admin-Setup#setup-payment-processing-profile)
2. Set up Pay By Link config Record
3. Set up SCIS (if applicable)
4. Processing payments through SuiteApp
5. Uninstalling the SuiteBundle – Before uninstalling, ensure that all Pay by Link URLs generated through the SuiteBundle have been used and that the corresponding payments have been collected. Once the SuiteBundle is uninstalled, any Pay by Link created from it—whether linked to a transaction or generated manually—will no longer function. Additionally, confirm that all of your business processes are fully operational in the SuiteApp before proceeding with the uninstallation of your SuiteBundle.

![Instructional screenshot from source page 49](assets/page-049-image-039.png)

Caution: Uninstalling the SuiteBundle will permanently remove all bundle-related objects and

instances, including any associated custom records. It will also inactivate the SuiteBundle Payment Processing Profile. If you are using SuiteCommerce InStore (SCIS), uninstalling the SuiteBundle will delete all terminal results. Additionally, the re-authorization process will no longer be able to void any previous transactions once they are re-authorized.

<table>
<tr>
<td width="40"><img src="assets/page-049-image-040.png" alt="Information" width="24"></td>
<td><strong>Note:</strong> The SuiteApp contains similar objects to those in the SuiteBundle, but with different NetSuite internal IDs. However, the SuiteApp includes built-in logic that displays only the fields relevant to the user, based on the Payment Processing Profile selected for processing the payment.</td>
</tr>
</table>

### Uninstalling the SuiteApp

To uninstall the SuiteApp, follow these steps:

1. Navigate to Customization > SuiteCloud Development > Installed SuiteApps

![Instructional screenshot from source page 49](assets/page-049-image-041.png)

2. Click on beside the SuiteApp and select Uninstall

---

## External references from the source document

> These are intentionally not clickable. They are marked red for review so the published Wiki keeps internal links only.

- 🔴 **EXTERNAL - source page 46:** Customer Area — `https://ca-test.adyen.com/`
- 🔴 **EXTERNAL - source page 46:** Step 1 — `https://docs.adyen.com/plugins/netsuite/set-up-point-of-sale#step-1-set-up-your-adyen-customer-area`
- 🔴 **EXTERNAL - source page 47:** Customer Area — `https://ca-test.adyen.com/`
- 🔴 **EXTERNAL - source page 48:** L in the Term Customer Area — `https://ca-test.adyen.com/`
- 🔴 **EXTERNAL - source page 48:** POS Support team — `https://adyen.zendesk.com/agent`
- 🔴 **EXTERNAL - source page 49:** Set up SCIS — `https://docs.adyen.com/plugins/netsuite/set-up-point-of-sale/#create-scis-payment-method-instance`

---

[← Previous: Email Alerts and Pay by Link](Email-Alerts-and-Pay-by-Link) · [Home](Home) · [Next: End User Guide →](End-User-Guide)
