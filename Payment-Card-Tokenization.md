# Payment Card Tokenization

[← Previous: ACH Processing](ACH-Processing) · [Home](Home) · [Next: Alternative Payments and Chargebacks →](Alternative-Payments-and-Chargebacks)

## Documentation feedback

Found something unclear, incorrect, or missing?

[![Provide Feedback](https://img.shields.io/badge/Provide%20Feedback%20for%20Document-Open%20Form-blue)](https://github.com/Adyen/adyen-payments-suiteapp-for-netsuite/issues/new?template=documentation-feedback.yml)

---


## Payment Card Tokenization

### Back Office processing

<table>
<tr>
<td width="40"><img src="assets/page-087-image-104.png" alt="Information" width="24"></td>
<td><strong>Note:</strong> You can tokenize any payment card created on a transaction record under the Billing tab by enabling “REPLACE PAYMENT CARD BY TOKEN“ on the Adyen Payment Processing Profile.</td>
</tr>
</table>

#### Creating Payment Card Token on the Customer Record

Creating a Payment Card Token payment method that can be used for performing back office transactions.

1. Navigate to List > Relationship > Customer

1. Click on View on the customer you want to add a payment card Token

1. Under the Financial sub-tab, navigate to Payment Instruments and click New Payment Card

Token

<p align="center">
  <kbd><img src="assets/page-088-image-105.png" alt="Instructional screenshot from source page 88"></kbd>
</p>
<br>

#### Sales Order - Authorization

Performing an Authorization on a credit card when saving a Sales Order.

1. Navigate to Transactions > Sales > Enter Sales Orders.

1. Complete the Sales Order form

1. Set the fields required for payment processing:

<p align="center">
  <kbd><img src="assets/page-088-image-106.png" alt="Instructional screenshot from source page 88"></kbd>
</p>
<br>

| Field | Description |
| --- | --- |
| **Payment Option** | Create a new Payment Card by clicking on the “+” next to the dropdown. To tokenize a payment card, ensure to enable the "Preserve on File" option when initially setting up the payment card. |
| **Payment Operation** | Set to Authorization Payment Processing |
| **Profile** | Set to your Adyen Payment Processing Profile |
| **Handling Mode** | Set to Process |

1. Click Save

1. Select the Customer from the transaction.

1. Navigate to Customer > Financial > Payment Instrument

1. View the Token Created for the Payment Card in the Payment Instrument

<p align="center">
  <kbd><img src="assets/page-089-image-107.png" alt="Instructional screenshot from source page 89"></kbd>
</p>
<br>

#### Cash Sale - Capture

Performing Cash Sale - Capture on an authorized Credit Card.

1. Navigate to Transactions > Sales and select an Authorized Sales Order

1. Click on Next Bill

1. Complete the Referenced Cash Sale form

1. Set the fields required for payment processing:

<p align="center">
  <kbd><img src="assets/page-089-image-108.png" alt="Instructional screenshot from source page 89"></kbd>
</p>
<br>

| Field | Description |
| --- | --- |
| **Payment Option** | Select an existing Payment Card token or create a new Payment Card, ensure to enable the "Preserve on File" option when setting up the payment card. |
| **Payment Operation** | Set to Capture Authorization Payment Processing |
| **Profile** | Set to your Adyen Payment Processing Profile |
| **Handling Mode** | Set to Process |

1. Click Save

1. Select the Customer from the transaction.

1. Navigate to Customer > Financial > Payment Instrument

1. View the Token Created for the Payment Card in the Payment Instrument

#### Customer Deposit - Sale

Recording a Customer Deposit with Sale Payment Operation.

1. Navigate to Transaction > Customer > Record Customer Deposits

1. Complete the Customer Deposit form

1. Set the fields required for Payment processing:

<p align="center">
  <kbd><img src="assets/page-090-image-109.png" alt="Instructional screenshot from source page 90"></kbd>
</p>
<br>

| Field | Description |
| --- | --- |
| **Payment Option** | Create a new Payment Card by clicking on the “+” next to the dropdown. To tokenize a payment card, ensure to enable the "Preserve on File" option when initially setting up the payment card. |
| **Payment Operation** | Set to Sale Payment Processing |
| **Profile** | Set to your Adyen Payment Processing Profile |
| **Handling Mode** | Set to Process |

1. Click Save

1. Select the Customer from the transaction.

1. Navigate to Customer > Financial > Payment Instrument

1. View the Token Created for the Payment Card in the Payment Instrument

#### Customer Payment - Sale

Accepting a Customer Payment with Sale Payment Operation.

1. Navigate to Transaction > Customer > Accept Customer Payment

1. Complete the Payment form

(Include Payment Amount and select an Invoice the Amount would apply to)

1. Under the Payment method tab set the fields required for Payment processing:

| Field | Description |
| --- | --- |
| **Payment Option** | Select an existing Payment Card token or create a new Payment Card, ensure to enable the "Preserve on File" option when setting up the payment card. |
| **Payment Operation** | Set to Sale Payment Processing |
| **Profile** | Set to your Adyen Payment Processing Profile |
| **Handling Mode** | Set to Process |

1. Click Save

1. Select the Customer from the transaction.

1. Navigate to Customer > Financial > Payment Instrument

1. View the Token Created for the Payment Card in the Payment Instrument

#### Refund

Cash Refund using Payment Card Token is similar to refunding Cash Refund - Refund, and Customer Refund using a Pay By Ref. Refund can be initiated from a Customer Payment and Customer Deposit

### SuiteCommerce Advanced (SCA)

<table>
<tr>
<td width="40"><img src="assets/page-093-image-110.png" alt="Information" width="24"></td>
<td><strong>Note:</strong> You can tokenize any payment card created via SCA by enabling REPLACE PAYMENT CARD BY TOKEN on the Adyen Payment Processing Profile.</td>
</tr>
</table>

<p align="center">
  <kbd><img src="assets/page-093-image-111.png" alt="Instructional screenshot from source page 93"></kbd>
</p>
<br>

#### Checkout - Authorization

Performing a Credit Card Authorization SuiteCommerce Advanced (SCA)

1. Navigate to the SuiteCommerce website

1. Add items to cart and continue to checkout.

1. On the checkout page, fill in Shipping and Billing address and select address for delivery

1. Choose a Payment Method (payment card token)

<p align="center">
  <kbd><img src="assets/page-093-image-112.png" alt="Instructional screenshot from source page 93"></kbd>
</p>
<br>

1. Enter Security Number and continue

1. Review Your Order

1. Place Order

This will trigger the Authorization function.

<p align="center">
  <kbd><img src="assets/page-094-image-113.png" alt="Instructional screenshot from source page 94"></kbd>
</p>
<br>

Navigate back to NetSuite User Interface, you can load the Sales Order that was created by looking

up the Order Number ID in the Global search. From the loaded order record,

Select the Customer from the transaction and Navigate to Customer > Financial > Payment

Instrument to View the Token Created for the Payment Card in the Payment Instrument tab.

### SuiteCommerce My Account

Processing an Invoice in SuiteCommerce My Account using a Credit card:

1. Log into your SuiteCommerce My Account

1. Scroll down to Billing and click

1. Click on Invoices

1. Select an invoice(s)

<p align="center">
  <kbd><img src="assets/page-095-image-114.png" alt="Instructional screenshot from source page 95"></kbd>
</p>
<br>

1. Click on Make Payment

<p align="center">
  <kbd><img src="assets/page-095-image-115.png" alt="Instructional screenshot from source page 95"></kbd>
</p>
<br>

1. Select payment card token to complete transaction

<p align="center">
  <kbd><img src="assets/page-096-image-116.png" alt="Instructional screenshot from source page 96"></kbd>
</p>
<br>

1. Click Add and Submit

<table>
<tr>
<td width="40"><img src="assets/page-096-image-117.png" alt="Information" width="24"></td>
<td><strong>Note:</strong> You can view the stored payment card tokens in the Setting Tab of SuiteCommerce My Account, In the Setting, Navigate to Credit Cards and stored Payment Cards are available to view.</td>
</tr>
</table>

<p align="center">
  <kbd><img src="assets/page-096-image-118.png" alt="Instructional screenshot from source page 96"></kbd>
</p>
<br>

### Adyen Pay By Link

#### Processing Payment Card tokens on Adyen Pay By Link on a Sales Order

Navigate to Transaction > Sales > Sales Order

1. Create new Sales Order

1. Fill all mandatory fields

1. Under the Billing Tab fill the following Tab

<p align="center">
  <kbd><img src="assets/page-097-image-119.png" alt="Instructional screenshot from source page 97"></kbd>
</p>
<br>

| Field | Description |
| --- | --- |
| **Payment Option** | Adyen Pay By Link (Select payment option selected for pay by link on the Payment Processing profile) |
| **Payment Operation** | Authorization/Sale Payment Processing |
| **Profile** | Set to your Adyen Payment Processing Profile |
| **Handling Mode** | Set to Process |

1. Click Save

1. Click on the Payment subtab under the Billing Tab

1. And click on the Generated Adyen Pay By Link

<p align="center">
  <kbd><img src="assets/page-097-image-120.png" alt="Instructional screenshot from source page 97"></kbd>
</p>
<br>

1. The system displays a list of accepted payment methods to complete payment.

1. Select tokenized Credit/Debit card payment method

<p align="center">
  <kbd><img src="assets/page-098-image-121.png" alt="Instructional screenshot from source page 98"></kbd>
</p>
<br>

1. Add payment card credentials

10.Click Pay

<p align="center">
  <kbd><img src="assets/page-098-image-122.png" alt="Instructional screenshot from source page 98"></kbd>
</p>
<br>

Note:

<img src="assets/page-098-image-123.png" alt="Information" width="24">

1. When tokenization is enabled in NetSuite and a customer enters their credit card details for the first time via Pay by Link, the card is tokenized on the Adyen side. The same token is also stored in NetSuite as a Payment Card Token or General Token, which can then be used for future transactions.sc 2. This token that will be created from the Pay By Link will be stored with the Card Brand and expiry date.

<p align="center">
  <kbd><img src="assets/page-099-image-124.png" alt="Instructional screenshot from source page 99"></kbd>
</p>
<br>

#### Processing Payment Card tokens on Adyen Pay By Link on a Customer Deposit

1. Navigate to Transaction > Customer > Record Customer Deposits

1. Complete the Customer Deposit form

1. Set the fields required for Payment processing:

| Field | Description |
| --- | --- |
| **Payment Option** | Adyen Pay By Link (Select payment option selected for pay by link on the Payment Processing profile) |
| **Payment Operation** | Set to Sale Payment Processing |
| **Profile** | Set to your Adyen Payment Processing Profile |
| **Handling Mode** | Set to Process |

1. Click Save

1. Click on the Payment subtab under the Billing Tab

1. And click on the Generated Adyen Pay By Link

<p align="center">
  <kbd><img src="assets/page-099-image-125.png" alt="Instructional screenshot from source page 99"></kbd>
</p>
<br>

1. The Adyen hosted page displays a list of accepted payment methods to complete payment.

1. Select existing payment card token payment method

<p align="center">
  <kbd><img src="assets/page-100-image-126.png" alt="Instructional screenshot from source page 100"></kbd>
</p>
<br>

14.Click Pay.

<p align="center">
  <kbd><img src="assets/page-100-image-127.png" alt="Instructional screenshot from source page 100"></kbd>
</p>
<br>

#### Processing Payment Card tokens on Adyen Pay By Link on an Invoice

1. Navigate to Transaction > Sales > Create Invoices

1. Complete the Invoice form with item(s)

1. On the Billing sub tab, ensure to add a valid Payment Processing profile to the ADYEN

SUITEAPP PAY BY LINK CONFIG field.

1. Click Save

1. Go back to the saved invoice, Under Billing sub tab Click on the generated Payment Link

<p align="center">
  <kbd><img src="assets/page-101-image-128.png" alt="Instructional screenshot from source page 101"></kbd>
</p>
<br>

1. System displays an Adyen Hosted page to select a tokenized Credit Card as Payment method 7. Select existing payment card token

<p align="center">
  <kbd><img src="assets/page-101-image-129.png" alt="Instructional screenshot from source page 101"></kbd>
</p>
<br>

1. Click Pay

---

[← Previous: ACH Processing](ACH-Processing) · [Home](Home) · [Next: Alternative Payments and Chargebacks →](Alternative-Payments-and-Chargebacks)
