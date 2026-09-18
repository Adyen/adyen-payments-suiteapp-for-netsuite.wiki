# Payment Instrument ON

[← Previous: End User Guide](End-User-Guide) · [Home](Home) · [Next: ACH Processing →](ACH-Processing)

## Documentation feedback

Found something unclear, incorrect, or missing?

[![Provide Feedback](https://img.shields.io/badge/Provide%20Feedback%20for%20Document-Open%20Form-blue)](https://github.com/Adyen/adyen-payments-suiteapp-for-netsuite/issues/new?template=documentation-feedback.yml)

---


## End User Guide - Payment Instrument ON

This section demonstrates the use of the Adyen SuitePayment SuiteApp when the Payment Instrument feature is enabled.

### Credit Card Processing - Back Office Processing

#### Sales Order - Authorization

Performing an Authorization on a credit card when saving a Sales Order.

1. Navigate to Transactions > Sales > Enter Sales Orders.

1. Complete the Sales Order form

1. Set the fields required for payment processing:

<p align="center">
  <kbd><img src="assets/page-052-image-042.png" alt="Instructional screenshot from source page 52"></kbd>
</p>
<br>

| Field | Description |
| --- | --- |
| **Payment Option** | Select an existing Payment Card Token or General Token from the dropdown, or create a new one by clicking the “+” icon next to the dropdown. |
| **Payment Operation** | Set to Authorization |
| **Payment Processing Profile** | Set to your Adyen Payment Processing Profile |
| **Handling Mode** | Set to Process |

1. Click Save

<table>
<tr>
<td width="40"><img src="assets/page-052-image-043.png" alt="Information" width="24"></td>
<td><strong>Note:</strong> You can also create a Payment Card on the Customer Record. 1. Navigate to List > Relationship > Customer</td>
</tr>
</table>

1. Click on View on the customer you want to add a payment card

1. Under the Financial sub-tab, navigate to Payment Instruments and click New Payment

Card

<p align="center">
  <kbd><img src="assets/page-053-image-044.png" alt="Instructional screenshot from source page 53"></kbd>
</p>
<br>

1. Set the fields required for payment card:

| Field | Description |
| --- | --- |
| **Type** | Select the type of payment card |
| **Payment Method** | Select the type of payment method |
| **Custome** | Automatically selected based on the customer on the orde |
| **Preserve on File** | Set to true to save the Card for future transactions |
| **Default** | Set to true to make this the default payment option for the custome |
| **Payment Card Numbe** | Enter the card numbe |
| **Expiration Date** | Enter the card expiration date Card Brand Enter the brand of the card (e.g. Visa) Card Type Select the type - Credit or Debit Cardholder Name Enter the cardholder’s name |
| **Card Street** | Enter the cardholder's street address |
| **Card Zip Code** | Enter the cardholder’s zip code |

1. Click Save

Performing Cash Sale - Capture on an Authorized Credit Card

1. Navigate to Transactions > Sales and select an Authorized Sales Order

1. Click on Next Bill

1. Complete the Referenced Cash Sale form

1. Set the fields required for payment processing:

| Field | Description |
| --- | --- |
| **Payment Option** | Select an existing Payment Card or create a new Payment Card |
| **Payment Operation** | Set to Capture Authorization Payment Processing |
| **Profile** | Set to your Adyen Payment Processing Profile |
| **Handling Mode** | Set to Process |

<p align="center">
  <kbd><img src="assets/page-054-image-045.png" alt="Instructional screenshot from source page 54"></kbd>
</p>
<br>

1. Click Save

#### Standalone Cash Sale - Sale

Processing Credit Card on a Standalone Cash Sale

1. Navigate to Transactions > Sales > Enter Cash Sale.

1. Complete the Sales Order form

1. Set the fields required for payment processing:

<p align="center">
  <kbd><img src="assets/page-055-image-046.png" alt="Instructional screenshot from source page 55"></kbd>
</p>
<br>

| Field | Description |
| --- | --- |
| **Payment Option** | Select an existing Payment Card Token or General Token from the dropdown, or create a new one by clicking the “+” icon next to the dropdown. |
| **Payment Operation** | Set to Sale |
| **Payment Processing Profile** | Set to your Adyen Payment Processing Profile |
| **Handling Mode** | Set to Process |

1. Click Save

#### Customer Deposit - Sale

1. Navigate to Transaction > Customer > Record Customer Deposits

1. Complete the Customer Deposit form

1. Set the fields required for Payment processing:

| Field | Description |
| --- | --- |
| **Payment Option** | Select an existing Payment Card or create a new Payment Card |
| **Payment Operation** | Set to Sale |
| **Payment Processing Profile** | Set to your Adyen Payment Processing Profile |
| **Handling Mode** | Set to Process |

<p align="center">
  <kbd><img src="assets/page-056-image-047.png" alt="Instructional screenshot from source page 56"></kbd>
</p>
<br>

1. Click Save

#### Customer Payment - Sale

Accepting a Customer Payment with Sale Payment Operation.

1. Navigate to Transaction > Customer > Accept Customer Payment

1. Complete the Payment form (Include Payment Amount and select an Invoice the Amount would apply to)

1. Under the Payment method tab set the fields required for Payment processing:

| Field | Description |
| --- | --- |
| **Payment Option** | Select an existing Payment Card or create a new Payment Card |
| **Payment Operation** | Set to Sale |
| **Payment Processing Profile** | Set to your Adyen Payment Processing Profile |
| **Handling Mode** | Set to Process |

<p align="center">
  <kbd><img src="assets/page-056-image-048.png" alt="Instructional screenshot from source page 56"></kbd>
</p>
<br>

1. Click Save

#### Cash Refund - Refund

Performing a REFUND for a credit card payment from a Cash Sale.

1. Navigate to the Cash Sale record in NetSuite.

<p align="center">
  <kbd><img src="assets/page-057-image-049.png" alt="Instructional screenshot from source page 57"></kbd>
</p>
<br>

1. Click the “Refund” button

1. Review the Cash Refund and modify as necessary.

1. Set the fields required for payment processing (these values should be defaulted):

<p align="center">
  <kbd><img src="assets/page-057-image-050.png" alt="Instructional screenshot from source page 57"></kbd>
</p>
<br>

| Field | Description |
| --- | --- |
| **Payment Option** | The original Payment Option |
| **Payment Operation** | Set to Refund |
| **Payment Processing Profile** | Set to your Adyen Payment Processing Profile |
| **Handling Mode** | Set to Process |

1. Click Save

#### Customer Refund - Pay By Ref

Processing a Customer Refund via Pay By Ref

1. Navigate to Transaction > Customer > Issue Customer Refund

1. Complete the form

1. Set the fields required for payment processing

<p align="center">
  <kbd><img src="assets/page-058-image-051.png" alt="Instructional screenshot from source page 58"></kbd>
</p>
<br>

| Field | Description |
| --- | --- |
| **Payment Option** | Select Pay By Ref |
| **Input P/N Ref** | Copy P/N Ref from previously processed transaction Payment Processing |
| **Profile** | Set to your Adyen Payment Processing Profile |
| **Handling Mode** | Set to Process |

1. Click Save.

#### Void Authorization - Sales order

Voiding an Authorization for a credit card payment from a Sales Order.

1. Navigate to an Authorized Sales Order record in NetSuite.

1. Click on the Edit

1. Under the Billing tab: change the Payment operation to Void Authorization and Handling Mode to Process.

<p align="center">
  <kbd><img src="assets/page-058-image-052.png" alt="Instructional screenshot from source page 58"></kbd>
</p>
<br>

4. Click the Save. A new payment event record will show that the Payment Authorization was voided at the bottom of the billing tab.

#### Adyen Pay By Link

This feature enables merchants to generate a Pay by Link to accept payments for an Authorization or Sale directly from a Sales Order, Invoice, or Customer Deposit.

It facilitates credit card payment collection through Adyen Pay by Link, initiated from a Sales Order.

##### Processing Payment Cards on Adyen Pay By Link on a Sales Order

1. Navigate to Transaction > Sales > Sales Order

1. Fill all mandatory fields

1. Under the Billing Tab fill the following Tab

<p align="center">
  <kbd><img src="assets/page-059-image-053.png" alt="Instructional screenshot from source page 59"></kbd>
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
  <kbd><img src="assets/page-059-image-054.png" alt="Instructional screenshot from source page 59"></kbd>
</p>
<br>

1. The system displays a list of accepted payment methods to complete payment.

<p align="center">
  <kbd><img src="assets/page-060-image-055.png" alt="Instructional screenshot from source page 60"></kbd>
</p>
<br>

*See the retained source-page imagery for page 60.*

1. Select Cards as payment method

1. Add payment card credentials

<p align="center">
  <kbd><img src="assets/page-061-image-056.png" alt="Instructional screenshot from source page 61"></kbd>
</p>
<br>

1. Click Pay

<table>
<tr>
<td width="40"><img src="assets/page-061-image-057.png" alt="Information" width="24"></td>
<td><strong>Note:</strong> Optional If authentication for 3DS 2.0 is enabled in Payment Processing Profile, the User may be subjected to a challenge by the issuing bank</td>
</tr>
</table>

<p align="center">
  <kbd><img src="assets/page-062-image-058.png" alt="Instructional screenshot from source page 62"></kbd>
</p>
<br>

1. Submit and Confirm the transaction is successful with a message set on the Theme record.

<p align="center">
  <kbd><img src="assets/page-062-image-059.png" alt="Instructional screenshot from source page 62"></kbd>
</p>
<br>

<p align="center">
  <kbd><img src="assets/page-063-image-060.png" alt="Instructional screenshot from source page 63"></kbd>
</p>
<br>

Note: In the case of a Sale payment operation, a Customer Deposit is generated

<img src="assets/page-063-image-061.png" alt="Information" width="24">

##### Processing Payment Cards on Adyen Pay By Link on a Customer Deposit

1. Navigate to Transaction > Customer > Record Customer Deposits

1. Complete the Customer Deposit form

<p align="center">
  <kbd><img src="assets/page-063-image-062.png" alt="Instructional screenshot from source page 63"></kbd>
</p>
<br>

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
  <kbd><img src="assets/page-064-image-063.png" alt="Instructional screenshot from source page 64"></kbd>
</p>
<br>

1. The system displays a list of accepted payment methods to complete payment.

<p align="center">
  <kbd><img src="assets/page-064-image-064.png" alt="Instructional screenshot from source page 64"></kbd>
</p>
<br>

1. Select Cards as payment method

<p align="center">
  <kbd><img src="assets/page-065-image-065.png" alt="Instructional screenshot from source page 65"></kbd>
</p>
<br>

1. Click Pay.

<table>
<tr>
<td width="40"><img src="assets/page-065-image-066.png" alt="Information" width="24"></td>
<td><strong>Note:</strong> Optional If authentication for 3DS 2.0 is enabled in Payment Processing Profile, the User may be subjected to a challenge by the issuing bank</td>
</tr>
</table>

<p align="center">
  <kbd><img src="assets/page-066-image-067.png" alt="Instructional screenshot from source page 66"></kbd>
</p>
<br>

10.Enter Password sent and Click OK.

<p align="center">
  <kbd><img src="assets/page-066-image-068.png" alt="Instructional screenshot from source page 66"></kbd>
</p>
<br>

<p align="center">
  <kbd><img src="assets/page-067-image-069.png" alt="Instructional screenshot from source page 67"></kbd>
</p>
<br>

##### Processing Payment Cards on Adyen Pay By Link on an Invoice

1. Navigate to Transaction > Sales > Create Invoices

1. Complete the Invoice form with item(s)

1. On the Billing sub tab, ensure to add a valid Payment Processing profile to the ADYEN

SUITEAPP PAY BY LINK CONFIG field.

1. Click Save

1. Go back to the saved invoice, Under Billing sub tab Click on the generated Payment Link

<p align="center">
  <kbd><img src="assets/page-067-image-070.png" alt="Instructional screenshot from source page 67"></kbd>
</p>
<br>

1. System displays an External Checkout page to select a Credit Card as Payment method

1. The system displays a list of accepted payment methods to complete payment.

<p align="center">
  <kbd><img src="assets/page-068-image-071.png" alt="Instructional screenshot from source page 68"></kbd>
</p>
<br>

1. Select Card payment method and add details

<p align="center">
  <kbd><img src="assets/page-069-image-072.png" alt="Instructional screenshot from source page 69"></kbd>
</p>
<br>

1. Click Pay

<table>
<tr>
<td width="40"><img src="assets/page-069-image-073.png" alt="Information" width="24"></td>
<td><strong>Note:</strong> Optional If authentication for 3DS 2.0 is enabled in Payment Processing Profile, the User may be subjected to a challenge by the issuing bank</td>
</tr>
</table>

<p align="center">
  <kbd><img src="assets/page-070-image-074.png" alt="Instructional screenshot from source page 70"></kbd>
</p>
<br>

1. Enter Password sent and Click OK.

<p align="center">
  <kbd><img src="assets/page-070-image-075.png" alt="Instructional screenshot from source page 70"></kbd>
</p>
<br>

#### SuiteCommerce Advanced (SCA)

##### Authorization - Checkout

Performing a Credit Card Authorization SuiteCommerce Advanced (SCA)

1. Navigate to the SuiteCommerce website

1. Add items to cart and continue to checkout.

1. On the checkout page, fill in Shipping and Billing address and select address for delivery

1. Choose a Payment Method (payment card / payment card token)

1. Enter Security Number and continue

<p align="center">
  <kbd><img src="assets/page-071-image-076.png" alt="Instructional screenshot from source page 71"></kbd>
</p>
<br>

1. Review Your Order

<p align="center">
  <kbd><img src="assets/page-071-image-077.png" alt="Instructional screenshot from source page 71"></kbd>
</p>
<br>

1. Place Order

1. This will trigger the Authorization function.

<table>
<tr>
<td width="40"><img src="assets/page-072-image-078.png" alt="Information" width="24"></td>
<td><strong>Note:</strong> Optional, If authentication for 3DS 2.0 is enabled in Payment Processing Profile, the User may be subjected to a challenge by the issuing bank</td>
</tr>
</table>

<p align="center">
  <kbd><img src="assets/page-072-image-079.png" alt="Instructional screenshot from source page 72"></kbd>
</p>
<br>

12.Enter Password sent and Click OK.

<p align="center">
  <kbd><img src="assets/page-073-image-080.png" alt="Instructional screenshot from source page 73"></kbd>
</p>
<br>

1. Enter the sent Code and Continue

<p align="center">
  <kbd><img src="assets/page-073-image-081.png" alt="Instructional screenshot from source page 73"></kbd>
</p>
<br>

Return to the NetSuite User Interface and load the created Sales Order by searching for the Order

Number ID. Once the order record is loaded, you can find the new Payment Event record at the bottom

of the billing tab to view further details regarding the Authorization.

<p align="center">
  <kbd><img src="assets/page-074-image-082.png" alt="Instructional screenshot from source page 74"></kbd>
</p>
<br>

#### SuiteCommerce My Account

Processing an Invoice in SuiteCommerce My Account using a Credit card:

1. Log into your SuiteCommerce My Account

1. Scroll down to Billing and click

1. Click on Invoices

1. Select an invoice(s)

1. Click on Make Payment

1. Set the fields required for payment card:

<p align="center">
  <kbd><img src="assets/page-075-image-083.png" alt="Instructional screenshot from source page 75"></kbd>
</p>
<br>

| Field | Description |
| --- | --- |
| **Credit Card Numbe** | Enter credit card numbe |
| **Credit Card Type** | Select Credit Card type |
| **Expiration Date** | Enter the card expiration date |
| **Name on Card** | Enter name on card Make this my default Credit Set to true to save the Card for future transactions Card |

1. Click Add and Submit

---

[← Previous: End User Guide](End-User-Guide) · [Home](Home) · [Next: ACH Processing →](ACH-Processing)
