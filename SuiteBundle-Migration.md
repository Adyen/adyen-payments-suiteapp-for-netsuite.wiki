# SuiteBundle Migration

[← Previous: Payment Instrument OFF](Payment-Instrument-OFF) · [Home](Home) · [Next: Release Notes and Revision History →](Release-Notes-and-Revision-History)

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
