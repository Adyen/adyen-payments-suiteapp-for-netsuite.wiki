# ACH Processing

[← Previous: Payment Instrument ON](Payment-Instrument-ON) · [Home](Home) · [Next: Payment Card Tokenization →](Payment-Card-Tokenization)

## Documentation feedback

Found something unclear, incorrect, or missing?

[![Provide Feedback](https://img.shields.io/badge/Provide%20Feedback%20for%20Document-Open%20Form-blue)](https://github.com/Adyen/adyen-payments-suiteapp-for-netsuite/issues/new?template=documentation-feedback.yml)

---


## Automated Clearing House (ACH)

Note: This only applies to Payment Instrument enabled

<img src="assets/page-076-image-084.png" alt="Information" width="24">

### Back Office Processing

#### Sales Order - Sale

Processing ACH on a Sales Order.

1. Navigate to Transactions > Sales > Enter Sales Orders.

1. Complete the Sales Order form

1. Set the fields required for payment processing:

<p align="center">
  <kbd><img src="assets/page-076-image-085.png" alt="Instructional screenshot from source page 76"></kbd>
</p>
<br>

| Field | Description |
| --- | --- |
| **Payment Option** | Select an existing ACH or create a new ACH payment method by clicking on the “+”. |
| **Payment Operation** | Set to Sale Payment Processing |
| **Profile** | Set to your Adyen Payment Processing Profile |
| **Handling Mode** | Set to Process |

1. Click Save

<table>
<tr>
<td width="40"><img src="assets/page-077-image-086.png" alt="Information" width="24"></td>
<td><strong>Note:</strong> You can create an ACH payment method on Customer record 1. Navigate to List > Relationship > Customer 2. Click on View on the customer you want to add a ACH 3. Under the Financial sub-tab, navigate to Payment Instruments and click New ACH</td>
</tr>
</table>

<p align="center">
  <kbd><img src="assets/page-077-image-087.png" alt="Instructional screenshot from source page 77"></kbd>
</p>
<br>

1. Set the fields required for payment card:

| Field | Description |
| --- | --- |
| **Type** | Select payment method type ACH |
| **Payment Method** | Select the type of payment method |
| **Custome** | Automatically selected based on the customer on the orde |
| **Preserve on File** | Set to true to save the ACH Credentials for future transactions |
| **Default** | Set to true to make this the default payment option for the custome |
| **Bank Account Numbe** | Enter the Account numbe |
| **Routing Numbe** | Enter Routing numbe |
| **Account** | Owner Name Enter the Account owners name |
| **Account Type** | Select an Account Type |
| **Bank Name** | Enter the Account owner’s bank Name |

1. Click Save

#### Standalone Cash Sale - Sale

Processing ACH on a Standalone Cash Sale

1. Navigate to Transactions > Sales > Enter Cash Sale.

1. Complete the Sales Order form

1. Set the fields required for payment processing:

<p align="center">
  <kbd><img src="assets/page-078-image-088.png" alt="Instructional screenshot from source page 78"></kbd>
</p>
<br>

| Field | Description |
| --- | --- |
| **Payment Option** | Select an existing ACH or create a new ACH payment method |
| **Payment Operation** | Set to Sale |
| **Payment Processing Profile** | Set to your Adyen Payment Processing Profile |
| **Handling Mode** | Set to Process |

1. Click Save

#### Customer Deposit - Sale

Processing a Customer Deposit on a Sales Order with ACH payment method

1. Navigate to Transaction > Customer > Record Customer Deposit

1. Complete the Customer deposit form

1. Set the fields required for payment processing:

<p align="center">
  <kbd><img src="assets/page-079-image-089.png" alt="Instructional screenshot from source page 79"></kbd>
</p>
<br>

| Field | Description |
| --- | --- |
| **Payment Option** | Select an existing ACH or create a new ACH payment method |
| **Payment Operation** | Set to Sale |
| **Payment Processing Profile** | Set to your Adyen Payment Processing Profile |
| **Handling Mode** | Set to Process |

1. Click Save

#### Customer Payment - Sale

Applying a Customer Payment on an invoice using ACH payment method.

1. Navigate to Transaction > Customer > Accept Customer Payment

1. Complete the Payment form

1. Set the fields required for payment processing:

<p align="center">
  <kbd><img src="assets/page-080-image-090.png" alt="Instructional screenshot from source page 80"></kbd>
</p>
<br>

| Field | Description |
| --- | --- |
| **Payment Option** | Select an existing ACH or create a new ACH payment method |
| **Payment Operation** | Set to Sale |
| **Payment Processing Profile** | Set to your Adyen Payment Processing Profile |
| **Handling Mode** | Set to Process |

1. Click Save

### Adyen Pay By Link

#### Processing ACH payment method on Adyen Pay By Link on a Sales Order

1. Navigate to Transaction > Sales > Sales Order

1. Create new Sales Order

1. Fill all mandatory fields

1. Under the Billing Tab fill the following Tab

<p align="center">
  <kbd><img src="assets/page-080-image-091.png" alt="Instructional screenshot from source page 80"></kbd>
</p>
<br>

| Field | Description |
| --- | --- |
| **Payment Option** | Adyen Pay By Link (Select payment option selected for pay by link on the Payment Processing profile) |
| **Payment Operation** | Authorization/Sale |
| **Payment Processing Profile** | Set to your Adyen Payment Processing Profile |
| **Handling Mode** | Set to Process |

1. Click Save

1. Click on the Payment subtab under the Billing Tab and click on the Generated Adyen Pay By

Link

<p align="center">
  <kbd><img src="assets/page-081-image-092.png" alt="Instructional screenshot from source page 81"></kbd>
</p>
<br>

1. The system displays a list of accepted payment methods to complete payment.

1. Select ACH and fill out all necessary fields:

<p align="center">
  <kbd><img src="assets/page-081-image-093.png" alt="Instructional screenshot from source page 81"></kbd>
</p>
<br>

<p align="center">
  <kbd><img src="assets/page-082-image-094.png" alt="Instructional screenshot from source page 82"></kbd>
</p>
<br>

1. Click Pay

<p align="center">
  <kbd><img src="assets/page-082-image-095.png" alt="Instructional screenshot from source page 82"></kbd>
</p>
<br>

#### Processing ACH on Adyen Pay By Link on a Customer Deposit

1. Navigate to Transaction > Customer > Record Customer Deposits

1. Complete the Customer Deposit form

1. Set the fields required for Payment processing:

| Field | Description |
| --- | --- |
| **Payment Option** | Adyen Pay By Link (Select payment option selected for pay by link on the Payment Processing profile) |
| **Payment Operation** | Set to Sale |
| **Payment Processing Profile** | Set to your Adyen Payment Processing Profile |
| **Handling Mode** | Set to Process |

1. Click Save

1. Click on the Payment subtab under the Billing Tab

1. And click on the Generated Adyen Pay By Link

<p align="center">
  <kbd><img src="assets/page-083-image-096.png" alt="Instructional screenshot from source page 83"></kbd>
</p>
<br>

1. The system displays a list of accepted payment methods to complete payment.

<p align="center">
  <kbd><img src="assets/page-084-image-097.png" alt="Instructional screenshot from source page 84"></kbd>
</p>
<br>

1. Enter Bank details for ACH payment method

<p align="center">
  <kbd><img src="assets/page-084-image-098.png" alt="Instructional screenshot from source page 84"></kbd>
</p>
<br>

13.Click Pay.

<p align="center">
  <kbd><img src="assets/page-085-image-099.png" alt="Instructional screenshot from source page 85"></kbd>
</p>
<br>

#### Processing ACH on Adyen Pay By Link on an Invoice

1. Navigate to Transaction > Sales > Create Invoices

1. Complete the Invoice form with item(s)

1. On the Billing sub tab, ensure to add a valid Payment Processing profile to the ADYEN

SUITEAPP PAY BY LINK CONFIG field.

1. Click Save

1. Go back to the saved invoice, Under Billing sub tab Click on the generated Payment Link

<p align="center">
  <kbd><img src="assets/page-085-image-100.png" alt="Instructional screenshot from source page 85"></kbd>
</p>
<br>

1. System displays an Adyen Hosted Page to select an ACH as Payment method

<p align="center">
  <kbd><img src="assets/page-086-image-101.png" alt="Instructional screenshot from source page 86"></kbd>
</p>
<br>

1. Select ACH payment method and add Bank details

<p align="center">
  <kbd><img src="assets/page-086-image-102.png" alt="Instructional screenshot from source page 86"></kbd>
</p>
<br>

1. Click Pay

<p align="center">
  <kbd><img src="assets/page-087-image-103.png" alt="Instructional screenshot from source page 87"></kbd>
</p>
<br>

#### Refund

Cash Refund using using ACH is similar to refunding Cash Refund - Refund, and Customer Refund using a Pay By Ref

---

[← Previous: Payment Instrument ON](Payment-Instrument-ON) · [Home](Home) · [Next: Payment Card Tokenization →](Payment-Card-Tokenization)
