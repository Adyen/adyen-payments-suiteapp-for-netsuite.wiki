# ACH Processing

[← Previous: Payment Instrument ON](Payment-Instrument-ON) · [Home](Home) · [Next: Payment Card Tokenization →](Payment-Card-Tokenization)

## Automated Clearing House (ACH)

Note: This only applies to Payment Instrument enabled


<img src="assets/page-076-image-084.png" alt="Information" width="24">



### Back Office Processing

#### Sales Order - Sale

Processing ACH on a Sales Order.

1. Navigate to Transactions > Sales > Enter Sales Orders.

1. Complete the Sales Order form

1. Set the fields required for payment processing:


![Instructional screenshot from source page 76](assets/page-076-image-085.png)



Field Description

Payment Option Select an existing ACH or create a new ACH payment method by clicking on the “+”.

Payment Operation Set to Sale

Payment Processing

Set to your Adyen Payment Processing Profile

Profile

Handling Mode Set to Process

1. Click Save




<table>
<tr>
<td width="40"><img src="assets/page-077-image-086.png" alt="Information" width="24"></td>
<td><strong>Note:</strong> You can create an ACH payment method on Customer record 1. Navigate to List > Relationship > Customer 2. Click on View on the customer you want to add a ACH 3. Under the Financial sub-tab, navigate to Payment Instruments and click New ACH</td>
</tr>
</table>



![Instructional screenshot from source page 77](assets/page-077-image-087.png)



1. Set the fields required for payment card:

Field Description

Type Select payment method type ACH

Payment Method Select the type of payment method

Customer Automatically selected based on the customer on the order

Preserve on File Set to true to save the ACH Credentials for future transactions



Default Set to true to make this the default payment option for the

customer

Bank Account Number Enter the Account number

Routing Number Enter Routing number

Account Owner Name Enter the Account owners name

Account Type Select an Account Type

Bank Name Enter the Account owner’s bank Name

1. Click Save

#### Standalone Cash Sale - Sale

Processing ACH on a Standalone Cash Sale

1. Navigate to Transactions > Sales > Enter Cash Sale.

1. Complete the Sales Order form

1. Set the fields required for payment processing:


![Instructional screenshot from source page 78](assets/page-078-image-088.png)



Field Description

Payment Option Select an existing ACH or create a new ACH payment method

Payment Operation Set to Sale

Set to your Adyen Payment Processing Profile

Payment Processing Profile



Field Description

Handling Mode Set to Process

1. Click Save

#### Customer Deposit - Sale

Processing a Customer Deposit on a Sales Order with ACH payment method

1. Navigate to Transaction > Customer > Record Customer Deposit

1. Complete the Customer deposit form

1. Set the fields required for payment processing:


![Instructional screenshot from source page 79](assets/page-079-image-089.png)



Field Description

Payment Option Select an existing ACH or create a new ACH payment method

Payment Operation Set to Sale

Set to your Adyen Payment Processing Profile

Payment Processing Profile

Handling Mode Set to Process

1. Click Save

#### Customer Payment - Sale

Applying a Customer Payment on an invoice using ACH payment method.

1. Navigate to Transaction > Customer > Accept Customer Payment

1. Complete the Payment form

1. Set the fields required for payment processing:




![Instructional screenshot from source page 80](assets/page-080-image-090.png)



Field Description

Payment Option Select an existing ACH or create a new ACH payment method

Payment Operation Set to Sale

Set to your Adyen Payment Processing Profile

Payment Processing Profile

Handling Mode Set to Process

1. Click Save

### Adyen Pay By Link

#### Processing ACH payment method on Adyen Pay By Link on a Sales Order

1. Navigate to Transaction > Sales > Sales Order

1. Create new Sales Order

1. Fill all mandatory fields

1. Under the Billing Tab fill the following Tab


![Instructional screenshot from source page 80](assets/page-080-image-091.png)



Field Description

Payment Option Adyen Pay By Link (Select payment option selected for pay by link on the Payment Processing profile)



Field Description

Payment Operation Authorization/Sale

Set to your Adyen Payment Processing Profile

Payment Processing Profile

Handling Mode Set to Process

1. Click Save

1. Click on the Payment subtab under the Billing Tab and click on the Generated Adyen Pay By

Link


![Instructional screenshot from source page 81](assets/page-081-image-092.png)



1. The system displays a list of accepted payment methods to complete payment.

1. Select ACH and fill out all necessary fields:


![Instructional screenshot from source page 81](assets/page-081-image-093.png)






![Instructional screenshot from source page 82](assets/page-082-image-094.png)



1. Click Pay


![Instructional screenshot from source page 82](assets/page-082-image-095.png)





#### Processing ACH on Adyen Pay By Link on a Customer Deposit

1. Navigate to Transaction > Customer > Record Customer Deposits

1. Complete the Customer Deposit form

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


![Instructional screenshot from source page 83](assets/page-083-image-096.png)



1. The system displays a list of accepted payment methods to complete payment.




![Instructional screenshot from source page 84](assets/page-084-image-097.png)



1. Enter Bank details for ACH payment method


![Instructional screenshot from source page 84](assets/page-084-image-098.png)





13.Click Pay.


![Instructional screenshot from source page 85](assets/page-085-image-099.png)



#### Processing ACH on Adyen Pay By Link on an Invoice

1. Navigate to Transaction > Sales > Create Invoices

1. Complete the Invoice form with item(s)

1. On the Billing sub tab, ensure to add a valid Payment Processing profile to the ADYEN

SUITEAPP PAY BY LINK CONFIG field.

1. Click Save

1. Go back to the saved invoice, Under Billing sub tab Click on the generated Payment Link


![Instructional screenshot from source page 85](assets/page-085-image-100.png)



1. System displays an Adyen Hosted Page to select an ACH as Payment method




![Instructional screenshot from source page 86](assets/page-086-image-101.png)



1. Select ACH payment method and add Bank details


![Instructional screenshot from source page 86](assets/page-086-image-102.png)



1. Click Pay




![Instructional screenshot from source page 87](assets/page-087-image-103.png)



#### Refund

Cash Refund using using ACH is similar to refunding Cash Refund - Refund, and Customer Refund using a Pay By Ref

---

## External references from the source document

> These are intentionally not clickable. They are marked red for review so the published Wiki keeps internal links only.

- 🔴 **EXTERNAL - source page 76:** new ACH payment method — `https://docs.google.com/document/d/1M2nRtKJ10jDzou3-Hubrwi3G-6wmj514/edit#heading=h.fvcbrez06xzi`

---

[← Previous: Payment Instrument ON](Payment-Instrument-ON) · [Home](Home) · [Next: Payment Card Tokenization →](Payment-Card-Tokenization)
