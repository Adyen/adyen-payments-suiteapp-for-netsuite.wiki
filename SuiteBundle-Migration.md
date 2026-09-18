# SuiteBundle Migration

[← Previous: Payment Instrument OFF](Payment-Instrument-OFF) · [Home](Home) · [Next: Release Notes and Revision History →](Release-Notes-and-Revision-History)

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

Before completing the migration, confirm that:

- [Review and document the existing SuiteBundle setup](SuiteBundle-Migration#1-prepare-for-migration)
- [Install and configure the SuiteApp](SuiteBundle-Migration#2-install-and-configure-the-suiteapp)
- [Review and update custom dependencies](SuiteBundle-Migration#3-review-custom-dependencies)
- [Validate payment and integration scenarios](SuiteBundle-Migration#4-validate-the-suiteapp)
- [Cut over new transactions to the SuiteApp](SuiteBundle-Migration#5-cut-over-to-the-suiteapp)
- [Process existing SuiteBundle transactions](SuiteBundle-Migration#migration-activities---processing-suitebundle-transactions-through-suiteapp)
- [Confirm that SuiteBundle Pay by Link URLs are no longer required](SuiteBundle-Migration#6-complete-the-migration)
- [Verify payment results in NetSuite and Adyen](SuiteBundle-Migration#4-validate-the-suiteapp)
- [Obtain business and technical approval](SuiteBundle-Migration#6-complete-the-migration)
- [Uninstall the SuiteBundle after completing all validations](SuiteBundle-Migration#6-complete-the-migration)

<table>
  <tr>
    <td width="40" valign="top"><img src="assets/page-049-image-040.png" alt="Note" width="24"></td>
    <td><strong>Note:</strong> Keep a record of the final SuiteBundle and SuiteApp configuration for future support and audit purposes.</td>
  </tr>
</table>

## Migration Activities - Processing SuiteBundle transactions through SuiteApp

## Back office processing

This session details the steps to process payment transactions during migration from the Adyen

SuiteBundle to the Adyen SuiteApp. It covers scenarios for Authorization, Capture Authorization,

Standalone Sale, and Refund operations.

Once the SuiteApp is installed, it is recommended to use it exclusively for payment processing and

discontinue the use of the SuiteBundle. All new transactions should be captured through the SuiteApp,

while completing the capture process for any authorizations previously created in the SuiteBundle.

### Performing an Authorization in SuiteBundle and then Capture in SuiteApp

#### Step 1: Authorization in SuiteBundle

1. Navigate to Transactions > Sales > Enter Sales Orders.

1. Complete the Sales Order form

1. Set the fields required for payment processing:

<p align="center">
  <kbd><img src="assets/page-113-image-143.png" alt="Instructional screenshot from source page 113"></kbd>
</p>
<br>

| Field | Description |
| --- | --- |
| **Payment Option** | Select an existing Payment Card Token/General Token or create a new Payment Card/ACH by clicking on the “+” next to the dropdown. |
| **Payment Operation** | Set to Authorization |
| **Payment Processing Profile** | Set to your Adyen Bundle Payment Processing Profile |
| **Handling Mode** | Set to Process |

1. Click Save

#### Step 2: Capture Authorization in SuiteApp

1. Navigate to Transactions > Sales > Sales Order > List and select an Authorized Sales Order from Suite Bundle

1. Click on Next Bill

1. Complete the Referenced Cash Sale form

1. Set the fields required for payment processing:

| Field | Description |
| --- | --- |
| **Payment Option** | Select an existing Payment Card or create a new Payment Card |
| **Payment Operation** | Set to Capture Authorization |
| **Payment Processing Profile** | Set to your Adyen SuiteApp Payment Processing Profile |
| **Handling Mode** | Set to Process |

<p align="center">
  <kbd><img src="assets/page-114-image-144.png" alt="Instructional screenshot from source page 114"></kbd>
</p>
<br>

1. Click Save

<table>
<tr>
<td width="40"><img src="assets/page-114-image-145.png" alt="Information" width="24"></td>
<td><strong>Note:</strong> If you are capturing transactions in the SuiteApp that were authorized in the SuiteBundle automatically, ensure that a script or workflow is deployed to update the Payment Processing Profile field on the Cash Sale record so that it references the SuiteApp’s Payment Processing Profile.</td>
</tr>
</table>

### Processing a Standalone Cash Sale (Sale) – SuiteBundle and Refund on SuiteApp

#### Step 1: Charge a standalone Cash Sale

1. Navigate to Transactions > Sales > Enter Cash Sale.

1. Complete the Sales Order form

1. Set the fields required for payment processing:

<p align="center">
  <kbd><img src="assets/page-115-image-146.png" alt="Instructional screenshot from source page 115"></kbd>
</p>
<br>

| Field | Description |
| --- | --- |
| **Payment Option** | Select an existing Payment or create a new payment card May method |
| **Payment Operation** | Set to Sale |
| **Payment Processing Profile** | Set to your Adyen Bundle Payment Processing Profile |
| **Handling Mode** | Set to Process |

1. Click Save

#### Step 2: Performing a Cash Refund – SuiteApp

Processing Payment Card on a Cash Refund with Suite App Payment Processing Profile

1. Navigate to the Cash Sale record in NetSuite.

<p align="center">
  <kbd><img src="assets/page-115-image-147.png" alt="Instructional screenshot from source page 115"></kbd>
</p>
<br>

1. Click the “Refund” button

1. Review the Cash Refund and modify as necessary.

1. Under the Billing tab > Payment, Ensure the following fields are filled;

<p align="center">
  <kbd><img src="assets/page-116-image-148.png" alt="Instructional screenshot from source page 116"></kbd>
</p>
<br>

| Field | Description |
| --- | --- |
| **Payment Option** | The original Payment Option |
| **Payment Operation** | Set to Refund |
| **Payment Processing Profile** | Set to your Adyen SuiteApp Payment Processing Profile |
| **Handling Mode** | Set to Process |

1. Click Save

---

[← Previous: Payment Instrument OFF](Payment-Instrument-OFF) · [Home](Home) · [Next: Release Notes and Revision History →](Release-Notes-and-Revision-History)
