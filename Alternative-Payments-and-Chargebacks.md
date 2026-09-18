# Alternative Payments and Chargebacks

[← Previous: Payment Card Tokenization](Payment-Card-Tokenization) · [Home](Home) · [Next: Payment Instrument OFF →](Payment-Instrument-OFF)

## Documentation feedback

Found something unclear, incorrect, or missing?

[![Provide Feedback](https://img.shields.io/badge/Provide%20Feedback%20for%20Document-Open%20Form-blue)](https://github.com/Adyen/adyen-payments-suiteapp-for-netsuite/issues/new?template=documentation-feedback.yml)

---


## Alternative Payment Processing

Alternative Payment methods include Klarna, Google pay, Apple Pay and Local Local payment methods

such as Ali Pay. Below is a demonstration process for Klarna and Google pay checkout via SCA and

Pay by link.

### Performing Klarna checkout in SuiteCommerce Advanced (SCA)

1. Navigate to the SuiteCommerce website

1. Add items to cart and continue to checkout.

1. On the checkout page, fill in Shipping and Billing address and select address for delivery

1. Choose Klarna as payment method

<p align="center">
  <kbd><img src="assets/page-102-image-130.png" alt="Instructional screenshot from source page 102"></kbd>
</p>
<br>

<p align="center">
  <kbd><img src="assets/page-103-image-131.png" alt="Instructional screenshot from source page 103"></kbd>
</p>
<br>

1. Continue to External Checkout

<p align="center">
  <kbd><img src="assets/page-103-image-132.png" alt="Instructional screenshot from source page 103"></kbd>
</p>
<br>

1. System displays Hosted external checkout Page to complete payment using Klarna as alternative payment method

<p align="center">
  <kbd><img src="assets/page-104-image-133.png" alt="Instructional screenshot from source page 104"></kbd>
</p>
<br>

### Performing Google Pay checkout in PBL

Performing Google Pay checkout in PBL

#### Processing Payment Card tokens on Adyen Pay By Link on a Sales Order

Navigate to Transaction > Sales > Sales Order

1. Create new Sales Order

1. Fill all mandatory fields

1. Under the Billing Tab fill the following Tab

<p align="center">
  <kbd><img src="assets/page-105-image-134.png" alt="Instructional screenshot from source page 105"></kbd>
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

1. The system displays a list of accepted payment methods to complete payment.

1. Select Ali pay payment method

1. continue the process and Click Pay

<table>
<tr>
<td width="40"><img src="assets/page-105-image-135.png" alt="Information" width="24"></td>
<td><strong>Note:</strong> If the alternate payment method (APM) is tokenized during checkout through Pay By Link (PBL) or SuiteCommerce Advanced (SCA), a General Token Payment Instrument is created on the customer record under the Financial tab. The Payment Instrument will display the payment method type as its display name.</td>
</tr>
</table>

<p align="center">
  <kbd><img src="assets/page-105-image-136.png" alt="Instructional screenshot from source page 105"></kbd>
</p>
<br>

### Performing Ali Pay checkout in PBL

#### Processing Payment Card tokens on Adyen Pay By Link on a Sales Order

Navigate to Transaction > Sales > Sales Order

10.Create new Sales Order

1. Fill all mandatory fields

12.Under the Billing Tab fill the following Tab

<p align="center">
  <kbd><img src="assets/page-106-image-137.png" alt="Instructional screenshot from source page 106"></kbd>
</p>
<br>

| Field | Description |
| --- | --- |
| **Payment Option** | Adyen Pay By Link (Select payment option selected for pay by link on the Payment Processing profile) |
| **Payment Operation** | Authorization/Sale Payment Processing |
| **Profile** | Set to your Adyen Payment Processing Profile |
| **Handling Mode** | Set to Process |

13.Click Save

14.Click on the Payment subtab under the Billing Tab

15.And click on the Generated Adyen Pay By Link

16.The system displays a list of accepted payment methods to complete payment.

17.Select Ali pay payment method

18.continue the process and Click Pay

<table>
<tr>
<td width="40"><img src="assets/page-106-image-138.png" alt="Information" width="24"></td>
<td><strong>Note:</strong> If the alternate payment method (APM) is tokenized during checkout through Pay By Link (PBL) or SuiteCommerce Advanced (SCA), a General Token Payment Instrument is created on the customer record under the Financial tab. The Payment Instrument will display the payment method type as its display name.</td>
</tr>
</table>

<p align="center">
  <kbd><img src="assets/page-107-image-139.png" alt="Instructional screenshot from source page 107"></kbd>
</p>
<br>

## Chargeback Notifications

### Postback - Transaction Declined

To view your chargebacks in the NetSuite Customer Center, go to Transactions > Management > View chargeback notifications.

<p align="center">
  <kbd><img src="assets/page-107-image-140.png" alt="Instructional screenshot from source page 107"></kbd>
</p>
<br>

---

[← Previous: Payment Card Tokenization](Payment-Card-Tokenization) · [Home](Home) · [Next: Payment Instrument OFF →](Payment-Instrument-OFF)
