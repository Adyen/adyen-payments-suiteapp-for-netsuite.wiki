# In-person Payments and Admin Migration

[← Previous: Email Alerts and Pay by Link](Email-Alerts-and-Pay-by-Link) · [Home](Home) · [Next: End User Guide →](End-User-Guide)

## Documentation feedback

Found something unclear, incorrect, or missing?

[![Provide Feedback](https://img.shields.io/badge/Provide%20Feedback%20for%20Document-Open%20Form-blue)](https://github.com/Adyen/adyen-payments-suiteapp-for-netsuite/issues/new?template=documentation-feedback.yml)

---


<table>
  <tr>
    <td width="40" valign="top"><img src="assets/page-049-image-040.png" alt="Notice" width="24"></td>
    <td><strong>Migration notice for existing SuiteBundle merchants</strong><br><br>Merchants currently using the Adyen SuiteBundle must complete a controlled migration before processing payments exclusively through the Adyen SuitePayments SuiteApp. Installing the SuiteApp does not automatically replace SuiteBundle configurations or merchant customizations. Review and complete the migration guide below before discontinuing or uninstalling the SuiteBundle.</td>
  </tr>
</table>

## Merchant Migration from SuiteBundle to SuiteApp

This section is for merchants currently processing payments with the Adyen SuiteBundle who are moving to the Adyen SuitePayments SuiteApp. The SuiteApp was developed using the SuiteCloud Development Framework (SDF). The migration approach is designed to minimize disruption to existing payment processing while merchants configure and validate the SuiteApp.

The SuiteApp and SuiteBundle use similar NetSuite objects, but their internal IDs are different. Installing the SuiteApp does not automatically transfer or replace every SuiteBundle configuration. Complete and validate the SuiteApp configuration before discontinuing the SuiteBundle.

### Migration overview

| Phase | Merchant action | Completion criteria |
| --- | --- | --- |
| **1. Prepare** | Review the existing SuiteBundle configuration, payment methods, integrations, open authorizations, active Pay by Link URLs, and SCIS usage. | All dependencies and open transactions are identified. |
| **2. Configure** | Install and configure the SuiteApp in a sandbox or test account. | SuiteApp configuration matches the merchant's required payment flows. |
| **3. Validate** | Test the supported transaction and integration scenarios. | Required tests pass and results are confirmed in NetSuite and Adyen. |
| **4. Cut over** | Stop creating new transactions through the SuiteBundle and begin processing new transactions through the SuiteApp. | New payment activity uses the SuiteApp Payment Processing Profile. |
| **5. Complete** | Finish eligible open SuiteBundle transactions, confirm all SuiteBundle Pay by Link URLs are no longer required, and remove the SuiteBundle only after final approval. | No remaining business process depends on the SuiteBundle. |

### 1. Prepare for migration

Before installing or enabling the SuiteApp, document the merchant's current SuiteBundle setup, including:

- Payment Processing Profiles and the subsidiaries, currencies, accounts, and websites assigned to them.
- Enabled payment methods and payment instruments.
- Pay by Link configuration and any outstanding payment links.
- SuiteCommerce Advanced (SCA), SuiteCommerce MyAccount, or SuiteCommerce InStore (SCIS) usage.
- Webhook and postback configurations.
- Custom scripts, workflows, searches, or integrations that reference SuiteBundle fields, records, scripts, or internal IDs.
- Open authorizations, captures, refunds, and other payment transactions that may remain in progress during cutover.

Complete the migration first in a sandbox or test account whenever possible. Do not uninstall the SuiteBundle during preparation or initial testing.

### 2. Install and configure the SuiteApp

Complete the following configuration in the SuiteApp:

1. [Install the Adyen SuitePayments SuiteApp](Admin-Setup#install-adyen-suitepayments-suiteapp).
2. [Enable the Adyen SuitePayments SuiteApp plug-in](Admin-Setup#enable-adyen-suitepayments-suiteapp-plug-in).
3. [Set up a SuiteApp Payment Processing Profile](Admin-Setup#setup-payment-processing-profile). Use a naming convention that clearly distinguishes it from the SuiteBundle profile.
4. Configure the required [payment methods](Payment-Methods-and-3D-Secure#setup-payment-methods).
5. If Pay by Link is used, complete the [Pay by Link configuration](Email-Alerts-and-Pay-by-Link#setup-pay-by-link-feature), including the SuiteApp configuration record.
6. If SCIS is used, complete [In-person Payments setup](In-person-Payments-and-Admin-Migration#setup-in-person-payments), including the SCIS payment method, Payment Processing Profile, device IDs, and postback URL.
7. [Enable External Role Access for Adyen scripts](Admin-Setup#enabling-external-role-access-for-adyen-scripts) where required.
8. Confirm that the SuiteApp webhooks and NetSuite postback URLs are configured for the correct environment.

### 3. Review custom dependencies

Search all merchant customizations for SuiteBundle-specific internal IDs. Update and test any dependency that must use a corresponding SuiteApp object, including:

- SuiteScripts and script parameters.
- Workflows and workflow actions.
- Saved searches, reports, and dashboards.
- Custom forms and custom fields.
- Integrations or middleware that reference SuiteBundle records or Payment Processing Profiles.

Do not assume that a SuiteBundle internal ID is the same in the SuiteApp. The SuiteApp includes logic that displays the fields relevant to the selected Payment Processing Profile, but merchant-created customizations must still be reviewed separately.

### 4. Validate the SuiteApp

Test each payment flow used by the merchant. The test scope should include, where applicable:

- Authorization and capture authorization.
- Standalone sale.
- Refund and void.
- Payment Card, Payment Card Token, General Token, ACH, and alternate payment methods.
- Pay by Link for every supported NetSuite transaction type.
- 3D Secure authentication.
- SuiteCommerce and SCIS payments.
- Webhook, postback, email alert, and exception handling.
- Accounting results, including Customer Deposits, Customer Payments, Cash Sales, and Cash Refunds.

For each test, confirm the NetSuite transaction status, Payment Event result, Adyen reference, related records, and expected accounting impact. Obtain merchant approval before production cutover.

### 5. Cut over to the SuiteApp

After validation is complete:

1. Select a cutover window and notify the affected merchant users.
2. Stop creating new payment transactions through the SuiteBundle.
3. Make the SuiteApp Payment Processing Profile available to the required roles, subsidiaries, forms, websites, and payment methods.
4. Begin processing all new transactions through the SuiteApp.
5. Monitor the first production transactions and confirm that webhooks, postbacks, related records, and accounting results are created successfully.
6. Keep the SuiteBundle installed until all required open items and active links have been reviewed.

Do not submit the same new payment transaction through both the SuiteBundle and SuiteApp.

### 6. Process existing SuiteBundle transactions

All new transactions should use the SuiteApp after cutover. Transactions initiated before cutover may require special handling:

- An authorization originally created through the SuiteBundle can be captured through the SuiteApp using the SuiteApp Payment Processing Profile.
- If NetSuite automatically creates the referenced Cash Sale with the SuiteBundle profile, deploy an approved script or workflow to update the Payment Processing Profile to the SuiteApp profile before capture.
- Refunds for eligible SuiteBundle sales can be processed through the SuiteApp by selecting the original payment option and the SuiteApp Payment Processing Profile.

Follow the detailed [SuiteBundle transaction migration scenarios](SuiteBundle-Migration#migration-activities---processing-suitebundle-transactions-through-suiteapp) for authorization, capture, standalone sale, and refund processing.

### 7. Complete the migration

Before uninstalling the SuiteBundle, confirm all of the following:

- Required SuiteApp production tests have passed.
- New transactions are processing exclusively through the SuiteApp.
- Open SuiteBundle authorizations and related transactions have been reviewed.
- All SuiteBundle-generated Pay by Link URLs have been used, expired, cancelled, or replaced. These links will no longer function after the SuiteBundle is removed.
- SCIS terminal results and any required historical information have been retained according to the merchant's requirements.
- Custom scripts, workflows, saved searches, forms, and integrations no longer depend on SuiteBundle objects.
- Merchant stakeholders have approved the migration and SuiteBundle removal.

<table>
  <tr>
    <td width="40" valign="top"><img src="assets/page-049-image-039.png" alt="Caution" width="24"></td>
    <td><strong>Caution:</strong> Uninstalling the SuiteBundle permanently removes its bundle-related objects and custom-record instances, inactivates its Payment Processing Profile, and can remove SCIS terminal results. Reauthorization may no longer be able to void earlier transactions after they are reauthorized. Do not uninstall the SuiteBundle until the migration checklist is complete and the merchant has approved removal.</td>
  </tr>
</table>

If validation is unsuccessful, pause the cutover and resolve the issue before removing the SuiteBundle. Do not uninstall the SuiteBundle as a troubleshooting step.

### Migration completion checklist

- [ ] SuiteApp installed and plug-in enabled.
- [ ] SuiteApp Payment Processing Profile configured.
- [ ] Required payment methods configured.
- [ ] Pay by Link and SCIS configured, if applicable.
- [ ] External role access reviewed.
- [ ] Custom dependencies reviewed and updated.
- [ ] Sandbox or test validation completed.
- [ ] Production cutover completed and monitored.
- [ ] Open SuiteBundle transactions reviewed.
- [ ] SuiteBundle-generated Pay by Link URLs resolved.
- [ ] Merchant approval received before SuiteBundle removal.

<table>
  <tr>
    <td width="40" valign="top"><img src="assets/page-049-image-040.png" alt="Note" width="24"></td>
    <td><strong>Note:</strong> Keep a record of the final SuiteBundle and SuiteApp configuration, validation evidence, cutover date, known exceptions, and merchant approval for future support and audit purposes.</td>
  </tr>
</table>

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

<p align="center">
  <kbd><img src="assets/page-045-image-037.png" alt="Instructional screenshot from source page 45"></kbd>
</p>
<br>

3. Set TYPE to EMV.
4. Select the DISPLAY IN WEBSITE checkbox.
5. Go to Commerce > InStore > Payment Methods > New.

<p align="center">
  <kbd><img src="assets/page-045-image-038.png" alt="Instructional screenshot from source page 45"></kbd>
</p>
<br>

6. Select the Payment method you created above.
7. Fill all necessary fields
8. Click Save

#### Create a Payment Processing Profile

Your POS implementation needs its own payment processing profile. To create a payment processing profile:

1. In your NetSuite Customer Center, go to Setup > Accounting > Payment Processing

Profiles > New.
2. In the Name column, find Adyen and select Add Profile. This opens a page for editing the new profile. Fill out the following fields:

| Field | Description |
| --- | --- |
| **Website** | Select the SCIS website. |
| **Name** | A unique name for this profile. |
| **Subsidiary** | The NetSuite Subsidiary for this profile. |
| **Settlement currency** | The currency in which Adyen should pay out to your bank account. |
| **Charge currency** | The currencies that Adyen will process for this profile. |
| **Settlement Bank Account** | The bank account that receives the payouts from Adyen. |
| **Test Mode** | Use Adyen test endpoints. If selected, this overrides the endpoint that you enter in the PRODUCTION ENDPOINT DOMAIN PREFIX below. |
| **Inactive** | Disable this payment processing profile. |

1. In the Authentication Credentials section, enter the username and basic authentication password that you set up in your Adyen Customer Area in Step 1.

1. In the Adyen SuitePayment Main Config section, fill out the following fields:

| Field | Description |
| --- | --- |
| **Merchant Account ID** | The name of your Adyen merchant account for which the POS payments will be processed. |
| **Production Endpoint Domain Prefix** | The live URL prefix from your Customer Area > Account> API URLs > Point of Sale. Example: `pos-payment-test`. This field is not used when you check the TEST MODE above. |
| **Shopper Interaction Override** | Select: POS |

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

<table>
  <tr>
    <td width="40" valign="top"><img src="assets/page-049-image-039.png" alt="Caution" width="24"></td>
    <td><strong>Caution:</strong> Uninstalling the SuiteBundle will permanently remove all bundle-related objects and instances, including any associated custom records. It will also inactivate the SuiteBundle Payment Processing Profile. If you are using SuiteCommerce InStore (SCIS), uninstalling the SuiteBundle will delete all terminal results. Additionally, the re-authorization process will no longer be able to void any previous transactions once they are re-authorized.</td>
  </tr>
</table>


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

[← Previous: Email Alerts and Pay by Link](Email-Alerts-and-Pay-by-Link) · [Home](Home) · [Next: End User Guide →](End-User-Guide)
