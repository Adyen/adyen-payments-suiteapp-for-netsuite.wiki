# Payment Methods and 3D Secure

[← Previous: Admin Setup](Admin-Setup) · [Home](Home) · [Next: Email Alerts and Pay by Link →](Email-Alerts-and-Pay-by-Link)

## Documentation feedback

Found something unclear, incorrect, or missing?

[![Provide Feedback](https://img.shields.io/badge/Provide%20Feedback%20for%20Document-Open%20Form-blue)](https://github.com/Adyen/adyen-payments-suiteapp-for-netsuite/issues/new?template=documentation-feedback.yml)

---



## On this page

- [Setup Payment Methods](#setup-payment-methods)
  - [Credit/Debit Card Payment Method](#setup-creditdebit-card-payment-method)
  - [ACH Direct Debit Payment Method](#setup-ach-direct-debit-payment-method)
  - [Alternate Payment Methods for SCA](#setup-alternate-payment-methods-for-sca)
    - [Klarna](#klarna)
  - [Payment Methods for Pay By Link](#setup-payment-methods-for-pay-by-link)
  - [Pay By Reference Payment Method](#setup-pay-by-reference-payment-method)
  - [Payment Card Token Payment Method](#setup-payment-card-token-payment-method)
  - [General Token Payment Method](#setup-general-token-payment-method)
- [3D Secure 2.0](#3d-secure-20)
- [Set up 3D Secure for SuiteCommerce Websites](#set-up-3d-secure-for-suitecommerce-websites)

---

## Setup Payment Methods

The following are the various Payment Methods that need to be setup:

1. Credit/Debit Card
2. ACH Direct Debit
3. Alternate Payment Methods for SCA
4. Pay By Link
5. Pay by Reference
6. Payment Card Token
7. General Token

### Setup Credit/Debit Card Payment Method

To setup the Credit/Debit Card Processing, the following steps must be completed:

1. Log in to your NetSuite Customer Center.
2. Go to Setup > Accounting > Accounting Lists > New.
3. Scroll down and Select Payment method.

<p align="center">
  <kbd><img src="assets/page-030-image-022.png" alt="Instructional screenshot from source page 30"></kbd>
</p>
<br>

1. Set the following fields on the Payment method form

| Field | Description |
| --- | --- |
| **Name** | Set the name of the Credit/Debit Card type. |
| **Type** | Payment Card |
| **Requires Line-Level Data** | Check this box to process L2/L3 data |
| **Associated Payment Processing Profiles** | Select the Adyen Payment Processing profile |
| **Countries** | Select the countries for which you want to show this payment method on your webstore. |
| **Display in website** | Select the DISPLAY IN WEB SITE checkbox when using SCA |
| **Card Brands** | Select the Card brand (required for SCA and Adyen Pay By Link). |
| **Account** | Select the Account to debit upon successful payment processing |
| **Payment Visuals** | web/standard |

1. Click Save

Standard Credit Card Payment Method setup

| Field | VISA | MasterCard | Discover | American Express |
| --- | --- | --- | --- | --- |
| **Name** | Visa | Master Card | Discover | American Express |
| **Type** | Payment Card | Payment Card | Payment Card | Payment Card |
| **Requires Line-Level Data** | ✅ | ✅ | ✅ | ✅ |
| **Card Brands** | VISA | MASTERCARD | DISCOVER | AMEX |
| **Payment Visuals** | web/standard | web/standard | web/standard | web/standard |

Payment Visuals: image url /images/icons/c reditcard/pmt_v isa.gif

### Setup ACH Direct Debit Payment Method

1. Log in to your NetSuite Customer Center.
2. Go to Setup > Accounting > Accounting Lists > New.
3. Select Payment method.

<p align="center">
  <kbd><img src="assets/page-032-image-023.png" alt="Instructional screenshot from source page 32"></kbd>
</p>
<br>

1. Set the following fields on the Payment method form

| Field | Description |
| --- | --- |
| **Name** | Set the name of the type. |
| **Type** | Select ACH |
| **Requires Line-Level Data** | Check this box to process L2/L3 data |
| **Associated Payment Processing Profiles** | Select your Adyen Processing Profile |
| **Countries** | Select the countries for which you want to show this payment method on your webstore. |
| **Display in website** | Select the DISPLAY IN WEB SITE checkbox when using SCA. |
| **Account** | Select the Account to Debit when the payment method is processed. |
| **Payment Visuals** | Go to Payment Visuals and fill out the FLAGS and URL fields. |

1. Click Save

### Setup Alternate Payment Methods for SCA

#### Klarna

If you plan to accept Klarna payments, you must create a separate payment method instance specifically for Klarna. When configuring Klarna, ensure that your Payment Processing Profiles have the Support Line Level Data checkbox enabled. This setting is required for Klarna transactions to process correctly.

1. Log in to your NetSuite
2. Go to Setup > Accounting > Accounting Lists > New.
3. Select Payment method.

<p align="center">
  <kbd><img src="assets/page-033-image-024.png" alt="Instructional screenshot from source page 33"></kbd>
</p>
<br>

1. Set the following fields on the Payment method form

| Field | Description |
| --- | --- |
| **Name** | Set the name of the type. |
| **Type** | Select External Checkout |
| **Requires Line-Level Data** | Check this box to process L2/L3 data |
| **Associated Payment Processing Profiles** | Select your Adyen Processing Profile |
| **Countries** | Select the countries for which you want to show this payment method on your webstore. |
| **Display in website** | Select the DISPLAY IN WEB SITE checkbox when using SCA. |
| **Account** | Select the Account to which payment method will be processed. |
| **Payment Visuals** | Go to Payment Visuals and fill out the FLAGS and URL fields. |

1. Click Save

<table>
  <tr>
    <td width="40" valign="top"><img src="assets/page-034-image-025.png" alt="Note" width="24"></td>
    <td><strong>Note</strong><br><br>1. Select Klarna in the "Klarna Payment Method" field on the Payment Process Profile, and also in the "Support Payment Methods" field on the Payment Process Profile.<br><br>2. For all alternate payment methods used in SCA—such as Klarna - Customers will be presented with payment options available in their region. These options are determined by the payment methods enabled in your Adyen Customer Area. If you wish to limit the payment methods displayed to customers, you must enable only the required payment methods. Configuration Steps:<br><br>1. Create a New Alternate Payment Method Record - Navigate to the custom record type: Adyen Alternate Payment Method [customrecord_esad_ext_payment_method_app]. - Create a new record.<br><br>2. Specify the Payment Method - In the Payment Method field, select the specific payment method you wish to enable for SCA.<br><br>3. Define Allowed Payment Method Types - In the Adyen Payment Method Type field, enter one or more valid Adyen payment method types, referencing the official Adyen documentation: Adyen Payment Method Types. - If enabling multiple payment method types (e.g., Klarna), separate each entry with a comma.</td>
  </tr>
</table>

### Setup Payment Methods for Pay By Link

1. Log in to your NetSuite
2. Go to Setup > Accounting > Accounting Lists > New.
3. Select Payment method.

<p align="center">
  <kbd><img src="assets/page-035-image-026.png" alt="Instructional screenshot from source page 35"></kbd>
</p>
<br>

1. Set the following fields on the Payment method form

| Field | Description |
| --- | --- |
| **Name** | Set the name of the type. |
| **Type** | Select External Checkout |
| **Requires Line-Level Data** | Check this box to process L2/L3 data |
| **Associated Payment Processing Profiles** | Select your Adyen Processing Profile |
| **Countries** | Select the countries for which you want to show this payment method on your webstore. |
| **Display in website** | Select the DISPLAY IN WEB SITE checkbox when using SCA. |
| **Account** | Select the Account to which payment method will be processed. |
| **Payment Visuals** | Go to Payment Visuals and fill out the FLAGS and URL fields. |

1. Click Save

### Setup Pay By Reference Payment Method

1. Log in to your NetSuite
2. Go to Setup > Accounting > Accounting Lists > New.
3. Select Payment method.

<p align="center">
  <kbd><img src="assets/page-036-image-027.png" alt="Instructional screenshot from source page 36"></kbd>
</p>
<br>

1. Set the following fields on the Payment method form

| Field | Description |
| --- | --- |
| **Name** | Set the name of the type. |
| **Type** | Set to Pay By reference |
| **Requires Line-Level Data** | Check this box to process L2/L3 data |
| **Associated Payment Processing Profiles** | Select your Adyen Processing Profile |
| **Countries** | Select the countries for which you want to show this payment method on your webstore. |
| **Display in website** | Select the DISPLAY IN WEB SITE checkbox when using SCA. |
| **Account** | Select the Account to which payment method will be processed. |
| **Payment Visuals** | Go to Payment Visuals and fill out the FLAGS and URL fields. |

1. Click Save

Note: Pay By Reference works when Payment Instrument is turned on

<img src="assets/page-037-image-028.png" alt="Information" width="24">

### Setup Payment Card Token Payment Method

1. Log in to your NetSuite Customer Center.
2. Go to Setup > Accounting > Accounting Lists > New.
3. Select Payment method.

<p align="center">
  <kbd><img src="assets/page-037-image-029.png" alt="Instructional screenshot from source page 37"></kbd>
</p>
<br>

1. Set the following fields on the Payment method form

| Field | Description |
| --- | --- |
| **Name** | Set the name of the type. |
| **Type** | Set to Payment Card Token |
| **Requires Line-Level Data** | Check this box to process L2/L3 data |
| **Associated Payment Processing Profiles** | Select your Adyen Processing Profile |
| **Countries** | Select the countries for which you want to show this payment method on your webstore. |
| **Display in website** | Select the DISPLAY IN WEB SITE checkbox when using SCA. |
| **Account** | Select the Account to which payment method will be processed. |
| **Payment Visuals** | Go to Payment Visuals and fill out the FLAGS and URL fields. |

1. Click Save

### Setup General Token Payment Method

1. Log in to your NetSuite Customer Center.
2. Go to Setup > Accounting > Accounting Lists > New.
3. Select Payment method.

<p align="center">
  <kbd><img src="assets/page-038-image-030.png" alt="Instructional screenshot from source page 38"></kbd>
</p>
<br>

1. Set the following fields on the Payment method form

| Field | Description |
| --- | --- |
| **Name** | Set the name of the type. |
| **Type** | Set to General Token |
| **Requires Line-Level Data** | Check this box to process L2/L3 data |
| **Associated Payment Processing Profiles** | Select your Adyen Processing Profile |
| **Countries** | Select the countries for which you want to show this payment method on your webstore. |
| **Display in website** | Select the DISPLAY IN WEB SITE checkbox when using SCA. |
| **Account** | Select the Account to which payment method will be processed. |
| **Payment Visuals** | Go to Payment Visuals and fill out the FLAGS and URL fields. |

1. Click Save

## 3D Secure 2.0

3D Secure 2.0 is an authentication protocol that enhances online payment security by enabling the issuing bank to verify the cardholder’s identity through secure communication with the acquirer and card networks like Visa, Mastercard and Discover.

Setup 3DS 2.0 on Payment Processing Profile

1. Navigate to Setup > Accounting > Payment Processing Profile > Edit
2. Find the Enable 3DS 2.0 checkbox and ensure it is checked.

1. Scroll down to Payment Information and under the Gateway Requests Types ensure authentication is selected

<p align="center">
  <kbd><img src="assets/page-039-image-031.png" alt="Instructional screenshot from source page 39"></kbd>
</p>
<br>

1. Click Save.

<table>
<tr>
<td width="40"><img src="assets/page-039-image-032.png" alt="Information" width="24"></td>
<td><strong>Note:</strong> The Above Setup instructions is to enable the 3DS 2.0 functionality for Payment Link and Pay By Link. To enable 3DS 2.0 for SuiteCommerce Advanced and SuiteCommerce My Account, ensure the below additional steps are configured.</td>
</tr>
</table>

## Set up 3D Secure for SuiteCommerce Websites

To enable 3D Secure payments for your SuiteCommerce website:

1. In NetSuite, go to Commerce > Websites > Configuration.
2. Select your website and domain
3. Click Configure

<p align="center">
  <kbd><img src="assets/page-040-image-033.png" alt="Instructional screenshot from source page 40"></kbd>
</p>
<br>

1. Go to the Payment Instruments & Methods.

1. Select the Enable 3D Secure Payments checkbox.

<p align="center">
  <kbd><img src="assets/page-040-image-034.png" alt="Instructional screenshot from source page 40"></kbd>
</p>
<br>

1. Select Save.

<table>
<tr>
<td width="40"><img src="assets/page-040-image-035.png" alt="Information" width="24"></td>
<td><strong>Note:</strong> NetSuite 3D Secure 1.0, a former method for enhancing payment security, is no longer supported. Support for 3D Secure 1.0 ended on October 15, 2022, according to Oracle.</td>
</tr>
</table>

---

[← Previous: Admin Setup](Admin-Setup) · [Home](Home) · [Next: Email Alerts and Pay by Link →](Email-Alerts-and-Pay-by-Link)
