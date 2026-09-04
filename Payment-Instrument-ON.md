# Payment Instrument ON

[← Previous: End User Guide](End-User-Guide) · [Home](Home) · [Next: ACH Processing →](ACH-Processing)

## End User Guide - Payment Instrument ON

This section demonstrates the use of the Adyen SuitePayment SuiteApp when the Payment Instrument feature is enabled.

### Credit Card Processing - Back Office Processing

#### Sales Order - Authorization

Performing an Authorization on a credit card when saving a Sales Order.

1. Navigate to Transactions > Sales > Enter Sales Orders.

1. Complete the Sales Order form

1. Set the fields required for payment processing:


![Instructional screenshot from source page 52](assets/page-052-image-042.png)



Field Description

Payment Option Select an existing Payment Card Token or General Token from the dropdown, or create a new one by clicking the “+” icon next to the dropdown.

Payment Operation Set to Authorization

Set to your Adyen Payment Processing Profile

Payment Processing Profile

Handling Mode Set to Process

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




![Instructional screenshot from source page 53](assets/page-053-image-044.png)



1. Set the fields required for payment card:

Field Description

Type Select the type of payment card

Payment Method Select the type of payment method

Customer Automatically selected based on the customer on the order

Preserve on File Set to true to save the Card for future transactions

Default Set to true to make this the default payment option for the

customer

Payment Card Number Enter the card number

Expiration Date Enter the card expiration date

Card Brand Enter the brand of the card (e.g. Visa)



Card Type Select the type - Credit or Debit

Cardholder Name Enter the cardholder’s name

Card Street Enter the cardholder's street address

Card Zip Code Enter the cardholder’s zip code

1. Click Save

Performing Cash Sale - Capture on an Authorized Credit Card

1. Navigate to Transactions > Sales and select an Authorized Sales Order

1. Click on Next Bill

1. Complete the Referenced Cash Sale form

1. Set the fields required for payment processing:

Field Description

Payment Option Select an existing Payment Card or create a new Payment Card

Payment Operation Set to Capture Authorization

Payment Processing

Set to your Adyen Payment Processing Profile

Profile

Handling Mode Set to Process


![Instructional screenshot from source page 54](assets/page-054-image-045.png)



1. Click Save

#### Standalone Cash Sale - Sale

Processing Credit Card on a Standalone Cash Sale

1. Navigate to Transactions > Sales > Enter Cash Sale.



1. Complete the Sales Order form

1. Set the fields required for payment processing:


![Instructional screenshot from source page 55](assets/page-055-image-046.png)



Field Description

Payment Option Select an existing Payment Card Token or General Token from the dropdown, or create a new one by clicking the “+” icon next to the dropdown.

Payment Operation Set to Sale

Set to your Adyen Payment Processing Profile

Payment Processing Profile

Handling Mode Set to Process

1. Click Save

#### Customer Deposit - Sale

1. Navigate to Transaction > Customer > Record Customer Deposits

1. Complete the Customer Deposit form

1. Set the fields required for Payment processing:

Field Description

Payment Option Select an existing Payment Card or create a new Payment Card

Payment Operation Set to Sale

Set to your Adyen Payment Processing Profile

Payment Processing Profile



Field Description

Handling Mode Set to Process


![Instructional screenshot from source page 56](assets/page-056-image-047.png)



1. Click Save

#### Customer Payment - Sale

Accepting a Customer Payment with Sale Payment Operation.

1. Navigate to Transaction > Customer > Accept Customer Payment

1. Complete the Payment form (Include Payment Amount and select an Invoice the Amount

would apply to)

1. Under the Payment method tab set the fields required for Payment processing:

Field Description

Payment Option Select an existing Payment Card or create a new Payment Card

Payment Operation Set to Sale

Set to your Adyen Payment Processing Profile

Payment Processing Profile

Handling Mode Set to Process


![Instructional screenshot from source page 56](assets/page-056-image-048.png)



1. Click Save



#### Cash Refund - Refund

Performing a REFUND for a credit card payment from a Cash Sale.

1. Navigate to the Cash Sale record in NetSuite.


![Instructional screenshot from source page 57](assets/page-057-image-049.png)



1. Click the “Refund” button

1. Review the Cash Refund and modify as necessary.

1. Set the fields required for payment processing (these values should be defaulted):


![Instructional screenshot from source page 57](assets/page-057-image-050.png)



Field Description

Payment Option The original Payment Option

Payment Operation Set to Refund

Set to your Adyen Payment Processing Profile

Payment Processing Profile

Handling Mode Set to Process

1. Click Save

#### Customer Refund - Pay By Ref

Processing a Customer Refund via Pay By Ref

1. Navigate to Transaction > Customer > Issue Customer Refund

1. Complete the form

1. Set the fields required for payment processing




![Instructional screenshot from source page 58](assets/page-058-image-051.png)



Field Description

Payment Option Select Pay By Ref

Input P/N Ref Copy P/N Ref from previously processed transaction

Payment Processing

Set to your Adyen Payment Processing Profile

Profile

Handling Mode Set to Process

1. Click Save.

#### Void Authorization - Sales order

Voiding an Authorization for a credit card payment from a Sales Order.

1. Navigate to an Authorized Sales Order record in NetSuite.

1. Click on the Edit

1. Under the Billing tab: change the Payment operation to Void Authorization and Handling Mode

to Process.


![Instructional screenshot from source page 58](assets/page-058-image-052.png)



4. Click the Save. A new payment event record will show that the Payment Authorization was voided at the bottom of the billing tab.



#### Adyen Pay By Link

This feature enables merchants to generate a Pay by Link to accept payments for an Authorization or Sale directly from a Sales Order, Invoice, or Customer Deposit.

It facilitates credit card payment collection through Adyen Pay by Link, initiated from a Sales Order.

##### Processing Payment Cards on Adyen Pay By Link on a Sales Order

1. Navigate to Transaction > Sales > Sales Order

1. Fill all mandatory fields

1. Under the Billing Tab fill the following Tab


![Instructional screenshot from source page 59](assets/page-059-image-053.png)



Field Description

Payment Option Adyen Pay By Link (Select payment option selected for pay by link on the Payment Processing profile)

Payment Operation Authorization/Sale

Payment Processing

Set to your Adyen Payment Processing Profile

Profile

Handling Mode Set to Process

1. Click Save

1. Click on the Payment subtab under the Billing Tab

1. And click on the Generated Adyen Pay By Link


![Instructional screenshot from source page 59](assets/page-059-image-054.png)



1. The system displays a list of accepted payment methods to complete payment.




![Instructional screenshot from source page 60](assets/page-060-image-055.png)



*See the retained source-page imagery for page 60.*



1. Select Cards as payment method

1. Add payment card credentials


![Instructional screenshot from source page 61](assets/page-061-image-056.png)



1. Click Pay


<table>
<tr>
<td width="40"><img src="assets/page-061-image-057.png" alt="Information" width="24"></td>
<td><strong>Note:</strong> Optional If authentication for 3DS 2.0 is enabled in Payment Processing Profile, the User may be subjected to a challenge by the issuing bank</td>
</tr>
</table>





![Instructional screenshot from source page 62](assets/page-062-image-058.png)



1. Submit and Confirm the transaction is successful with a message set on the Theme record.


![Instructional screenshot from source page 62](assets/page-062-image-059.png)






![Instructional screenshot from source page 63](assets/page-063-image-060.png)



Note: In the case of a Sale payment operation, a Customer Deposit is generated


<img src="assets/page-063-image-061.png" alt="Information" width="24">



##### Processing Payment Cards on Adyen Pay By Link on a Customer Deposit

1. Navigate to Transaction > Customer > Record Customer Deposits

1. Complete the Customer Deposit form


![Instructional screenshot from source page 63](assets/page-063-image-062.png)



1. Set the fields required for Payment processing:

Field Description

Payment Option Adyen Pay By Link (Select payment option selected for pay by link on the Payment Processing profile)

Payment Operation Set to Sale

Set to your Adyen Payment Processing Profile

Payment Processing Profile

Handling Mode Set to Process

1. Click Save

1. Click on the Payment subtab under the Billing Tab

1. And click on the Generated Adyen Pay By Link




![Instructional screenshot from source page 64](assets/page-064-image-063.png)



1. The system displays a list of accepted payment methods to complete payment.


![Instructional screenshot from source page 64](assets/page-064-image-064.png)



1. Select Cards as payment method




![Instructional screenshot from source page 65](assets/page-065-image-065.png)



1. Click Pay.


<table>
<tr>
<td width="40"><img src="assets/page-065-image-066.png" alt="Information" width="24"></td>
<td><strong>Note:</strong> Optional If authentication for 3DS 2.0 is enabled in Payment Processing Profile, the User may be subjected to a challenge by the issuing bank</td>
</tr>
</table>





![Instructional screenshot from source page 66](assets/page-066-image-067.png)



10.Enter Password sent and Click OK.


![Instructional screenshot from source page 66](assets/page-066-image-068.png)






![Instructional screenshot from source page 67](assets/page-067-image-069.png)



##### Processing Payment Cards on Adyen Pay By Link on an Invoice

1. Navigate to Transaction > Sales > Create Invoices

1. Complete the Invoice form with item(s)

1. On the Billing sub tab, ensure to add a valid Payment Processing profile to the ADYEN

SUITEAPP PAY BY LINK CONFIG field.

1. Click Save

1. Go back to the saved invoice, Under Billing sub tab Click on the generated Payment Link


![Instructional screenshot from source page 67](assets/page-067-image-070.png)



1. System displays an External Checkout page to select a Credit Card as Payment method

1. The system displays a list of accepted payment methods to complete payment.




![Instructional screenshot from source page 68](assets/page-068-image-071.png)



1. Select Card payment method and add details




![Instructional screenshot from source page 69](assets/page-069-image-072.png)



1. Click Pay


<table>
<tr>
<td width="40"><img src="assets/page-069-image-073.png" alt="Information" width="24"></td>
<td><strong>Note:</strong> Optional If authentication for 3DS 2.0 is enabled in Payment Processing Profile, the User may be subjected to a challenge by the issuing bank</td>
</tr>
</table>





![Instructional screenshot from source page 70](assets/page-070-image-074.png)



1. Enter Password sent and Click OK.


![Instructional screenshot from source page 70](assets/page-070-image-075.png)





#### SuiteCommerce Advanced (SCA)

##### Authorization - Checkout

Performing a Credit Card Authorization SuiteCommerce Advanced (SCA)

1. Navigate to the SuiteCommerce website

1. Add items to cart and continue to checkout.

1. On the checkout page, fill in Shipping and Billing address and select address for delivery

1. Choose a Payment Method (payment card / payment card token)

1. Enter Security Number and continue


![Instructional screenshot from source page 71](assets/page-071-image-076.png)



1. Review Your Order


![Instructional screenshot from source page 71](assets/page-071-image-077.png)





1. Place Order

1. This will trigger the Authorization function.


<table>
<tr>
<td width="40"><img src="assets/page-072-image-078.png" alt="Information" width="24"></td>
<td><strong>Note:</strong> Optional, If authentication for 3DS 2.0 is enabled in Payment Processing Profile, the User may be subjected to a challenge by the issuing bank</td>
</tr>
</table>



![Instructional screenshot from source page 72](assets/page-072-image-079.png)



12.Enter Password sent and Click OK.




![Instructional screenshot from source page 73](assets/page-073-image-080.png)



1. Enter the sent Code and Continue


![Instructional screenshot from source page 73](assets/page-073-image-081.png)



Return to the NetSuite User Interface and load the created Sales Order by searching for the Order

Number ID. Once the order record is loaded, you can find the new Payment Event record at the bottom

of the billing tab to view further details regarding the Authorization.




![Instructional screenshot from source page 74](assets/page-074-image-082.png)



#### SuiteCommerce My Account

Processing an Invoice in SuiteCommerce My Account using a Credit card:

1. Log into your SuiteCommerce My Account

1. Scroll down to Billing and click

1. Click on Invoices

1. Select an invoice(s)

1. Click on Make Payment

1. Set the fields required for payment card:




![Instructional screenshot from source page 75](assets/page-075-image-083.png)



Field Description

Credit Card Number Enter credit card number

Credit Card Type Select Credit Card type

Expiration Date Enter the card expiration date

Name on Card Enter name on card

Make this my default Credit

Set to true to save the Card for future transactions

Card

1. Click Add and Submit

---

## External references from the source document

> These are intentionally not clickable. They are marked red for review so the published Wiki keeps internal links only.

- 🔴 **EXTERNAL - source page 65:** Payment Processing Profile — `https://docs.google.com/document/d/1bqCuJWjhRYZynB3dYJQxkal4hBgl0LA2/edit?pli=1#heading=h.ac34ieqk3qkp`
- 🔴 **EXTERNAL - source page 69:** Payment Processing Profile — `https://docs.google.com/document/d/1bqCuJWjhRYZynB3dYJQxkal4hBgl0LA2/edit?pli=1#heading=h.ac34ieqk3qkp`
- 🔴 **EXTERNAL - source page 72:** Payment Processing Profile — `https://docs.google.com/document/d/1bqCuJWjhRYZynB3dYJQxkal4hBgl0LA2/edit?pli=1#heading=h.ac34ieqk3qkp`

---

[← Previous: End User Guide](End-User-Guide) · [Home](Home) · [Next: ACH Processing →](ACH-Processing)
