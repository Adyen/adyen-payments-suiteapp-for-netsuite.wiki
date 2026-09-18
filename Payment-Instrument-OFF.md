# Payment Instrument OFF

[← Previous: Alternative Payments and Chargebacks](Alternative-Payments-and-Chargebacks) · [Home](Home) · [Next: SuiteBundle Migration →](SuiteBundle-Migration)

## Documentation feedback

Found something unclear, incorrect, or missing?

[![Provide Feedback](https://img.shields.io/badge/Provide%20Feedback%20for%20Document-Open%20Form-blue)](https://github.com/Adyen/adyen-payments-suiteapp-for-netsuite/issues/new?template=documentation-feedback.yml)

---


## End User Guide - Payment Instrument OFF

This section demonstrates the use of the Adyen SuitePayment SuiteApp when the Payment Instrument feature is disabled.

### Credit Card Processing - Back Office Processing

#### Sales Order - Authorization

Performing an Authorization on a credit card when saving a Sales Order.

1. Navigate to Transactions > Sales > Enter Sales Orders.

1. Complete the Sales Order form

1. Set the fields required for payment processing:

<p align="center">
  <kbd><img src="assets/page-108-image-141.png" alt="Instructional screenshot from source page 108"></kbd>
</p>
<br>

| Field | Description |
| --- | --- |
| **Payment Method** | Select your customer's payment method here. |
| **Credit Card Select** | Select a credit card stored on the customer record to use as the payment method for this sale. Click New to add a new credit card. For details on credit cards on record, view the customer record at Lists > Relationships > Customers. |
| **Credit Card #** | If payment is by credit card, enter the card number here. Enter numbers only, without spaces. NetSuite is a secure site. If a NetSuite merchant gives a customer access to view payment information, only that merchant and that customer will be able to see this number. |
| **CSC** | Enter the three-digit security code from the back of the customer's credit card. |
| **Expires (MM/YYYY)** | Enter the three-digit security code from the back of the customer's credit card. |
| **Name on Card** | NetSuite enters the cardholder name from the default credit card on the customer's record. If the field contains no value or the wrong value, check the customer's record at Lists > Relationships > Customers. On the Financial subtab of the customer's record, verify that the Cardholder Name field contains the correct information. |
| **Card Street** | NetSuite enters the street address from the customer's billing address. If the field contains no value or the wrong value, check the customer's record at Lists > Relationships > Customers. On the Address subtab of the customer's record, make sure the default billing address contains the correct street address. |
| **Card Zip Code** | NetSuite enters the zip or postal code from the customer's billing address. If the field contains no value or the wrong value, check the customer's record at Lists > Relationships > Customers. On the Address subtab of the customer's record, make sure the default billing address contains the correct zip or postal code. |
| **Payment Processing Profile** | Select a payment processing profile. For details about payment processing profiles, click Help and read Setting Up Credit Card Processing Profiles in NetSuite. Get Authorization Check this box only if you have a merchant account with NetSuite. When you click Save, NetSuite sends a request to your payment gateway to process the request according to the processing profile settings. |

Note: If the payment processing profile supports sales and does not support authorization, the gateway performs a sale operation, and the collected funds are associated with the sales order as a customer deposit.

1. Click Save.

#### Standalone Cash Sale - Sale

Processing Credit Card on a Standalone Cash Sale

1. Navigate to Transactions > Sales > Enter Cash Sale.

1. Complete the Sales Order form

1. Set the fields required for payment processing:

<p align="center">
  <kbd><img src="assets/page-110-image-142.png" alt="Instructional screenshot from source page 110"></kbd>
</p>
<br>

| Field | Description |
| --- | --- |
| **Payment Method** | Select your customer's payment method here. |
| **Credit Card Select** | Select a credit card stored on the customer record to use as the payment method for this sale. Click New to add a new credit card. For details on credit cards on record, view the customer record at Lists > Relationships > Customers. |
| **Credit Card #** | If payment is by credit card, enter the card number here. Enter numbers only, without spaces. NetSuite is a secure site. If a NetSuite merchant gives a customer access to view payment information, only that merchant and that customer will be able to see this number. |
| **CSC** | Enter the three-digit security code from the back of the customer's credit card. |
| **Expires (MM/YYYY)** | Enter the three-digit security code from the back of the customer's credit card. |
| **Name on Card** | NetSuite enters the cardholder name from the default credit card on the customer's record. If the field contains no value or the wrong value, check the customer's record at Lists > Relationships > Customers. On the Financial subtab of the customer's record, verify that the Cardholder Name field contains the correct information. |
| **Card Street** | NetSuite enters the street address from the customer's billing address. If the field contains no value or the wrong value, check the customer's record at Lists > Relationships > Customers. On the Address subtab of the customer's record, make sure the default billing address contains the correct street address. |
| **Card Zip Code** | NetSuite enters the zip or postal code from the customer's billing address. If the field contains no value or the wrong value, check the customer's record at Lists > Relationships > Customers. On the Address subtab of the customer's record, make sure the default billing address contains the correct zip or postal code. |
| **Payment Processing Profile** | Select a payment processing profile. For details about payment processing profiles, click Help and read Setting Up Credit Card Processing Profiles in NetSuite. |
| **Charge Credit Card** | Place a check mark in this box only after the credit card charge has been validated outside NetSuite, such as by a card-swipe terminal. If you have a NetSuite Merchant account, then this field is automatically filled as soon as the charge is approved. |

1. Click Save.

---

[← Previous: Alternative Payments and Chargebacks](Alternative-Payments-and-Chargebacks) · [Home](Home) · [Next: SuiteBundle Migration →](SuiteBundle-Migration)
