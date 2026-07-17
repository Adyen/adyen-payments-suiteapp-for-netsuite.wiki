<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-c1b2f308-7fff-1978-5431-16b728f9d06c"><p dir="ltr" style="line-height:1.3800000000000001;text-align: justify;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:30pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Adyen SuitePayments SuiteApp</span></p><br /><p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;padding:3pt 0pt 0pt 0pt;"><br /></p><p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;"><br /></p><p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;"><br /></p><p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:30pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">Admin and End User Guide</span></p><br /><br /><br /><br /><br /><div dir="ltr" style="margin-left:0pt;" align="left">
Plug-in Release Version: | 2.X.XX
-- | --
Date: | Month XX, 2026
Document Version: | v.2

</div><p dir="ltr" style="line-height:1.3800000000000001;text-align: justify;margin-top:10pt;margin-bottom:0pt;"><span style="font-size:10pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:400;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;">When the payment operation is set to &quot;Sale&quot; on a Sales Order, NetSuite automatically records it as a Customer Deposit to ensure the correct general ledger impact.</span></p><br /><br /></b>Adyen SuitePayments SuiteApp







Admin and End User Guide










Plug-in Release Version:





2.X.XX
Date:
Month XX, 2026
Document Version:
v.2

Table of Contents

Introduction	5
Overview	6
Adyen Supported Payment Methods	6
Supported NetSuite Flow	6
Supported Business Processes	6
Native NetSuite Payment Operation Support	7
1. Admin Guide	8
Admin Guide Checklist	8
● Required Manual Configuration	8
Get Started	10
Setup your Adyen Customer Area	10
Setup your API credentials	10
Setup Capture Delay	10
Setup Webhooks	11
Setup your NetSuite Customer Account	13
Enable Features	13
Setup NetSuite Account Preferences	13
Install NetSuite Chargeback Workflow Bundle	15
Install Adyen SuitePayments SuiteApp	16
Enable Adyen SuitePayments SuiteApp plug-in	16
Setup Payment Processing Profile	16
Enabling External Role Access for Adyen Scripts	27
Required Manual Configuration	27
Suite App Upgrades	28
Reauthorization	29
Setup Reauthorization in NetSuite	29
Setup Payment Methods	30
Setup Credit/Debit Card Payment Method	30
Setup ACH Direct Debit Payment Method	32
Setup Alternate Payment Methods for SCA	33
Klarna	33
Setup Payment Methods for Pay By Link	35
Setup Pay By Reference Payment Method	36
Setup Payment Card Token Payment Method	37
Setup General Token Payment Method	38
3D Secure 2.0	39
Set up 3D Secure for SuiteCommerce Websites	39
Setup Email Alerts	40
Notification exceptions	40
Payment Event exceptions	42
Setup Pay by Link feature	43
Configure Pay by Link in Custom Preferences	43
Configure Pay by Link Record Configuration	44
Displaying Card Brand and Last Four Digits for Tokens Created via Pay By Link	45
Setup In-person Payments	46
Before you begin	46
Set up your NetSuite Customer Account	46
Enable Shipping Routes	46
Create a SCIS Payment Method Instance	46
Create a Payment Processing Profile	48
Set up device IDs	49
Enter the postback URL in the Terminal API settings	50
Steps for Migration from SuiteBundle to SuiteApp	51
Uninstalling the SuiteApp	51
End User Guide	52
End User Guide Checklist - Payment Instrument ON	52
End User Guide Checklist - Payment Instrument OFF	53
End User Guide - Payment Instrument ON	54
Credit Card Processing - Back Office Processing	54
Sales Order - Authorization	54
Standalone Cash Sale - Sale	56
Customer Deposit - Sale	57
Customer Payment - Sale	58
Cash Refund - Refund	59
Customer Refund - Pay By Ref	59
Void Authorization - Sales order	60
Adyen Pay By Link	61
Processing Payment Cards on Adyen Pay By Link on a Sales Order	61
Processing Payment Cards on Adyen Pay By Link on a Customer Deposit	65
Processing Payment Cards on Adyen Pay By Link on an Invoice	68
SuiteCommerce Advanced (SCA)	70
Authorization - Checkout	70
SuiteCommerce My Account	72
Automated Clearing House (ACH)	74
Back Office Processing	74
Sales Order - Sale	74
Standalone Cash Sale - Sale	76
Customer Deposit - Sale	77
Customer Payment - Sale	77
Adyen Pay By Link	78
Processing ACH payment method on Adyen Pay By Link on a Sales Order	78
Processing ACH on Adyen Pay By Link on a Customer Deposit	80
Processing ACH on Adyen Pay By Link on an Invoice	83
Refund	83
Payment Card Tokenization	84
Back Office processing	84
Creating Payment Card Token on the Customer Record	84
Sales Order - Authorization	85
Cash Sale - Capture	86
Customer Deposit - Sale	87
Customer Payment - Sale	87
Refund	88
SuiteCommerce Advanced (SCA)	89
Checkout - Authorization	89
SuiteCommerce My Account	90
Adyen Pay By Link	93
Processing Payment Card tokens on Adyen Pay By Link on a Sales Order	93
Processing Payment Card tokens on Adyen Pay By Link on a Customer Deposit	95
Processing Payment Card tokens on Adyen Pay By Link on an Invoice	97
Alternative Payment Processing	98
Performing Klarna checkout in SuiteCommerce Advanced (SCA)	98
Performing Google Pay checkout in PBL	101
Chargeback Notifications	102
Postback - Transaction Declined	102
End User Guide - Payment Instrument OFF	103
Credit Card Processing - Back Office Processing	103
Sales Order - Authorization	103
Standalone Cash Sale - Sale	105
Migration Activities - Processing SuiteBundle transactions through SuiteApp	108
Back office processing	108
Performing an Authorization in SuiteBundle and then Capture in SuiteApp	108
Step 1: Authorization in SuiteBundle	108
Step 2: Capture Authorization in SuiteApp	109
Processing a Standalone Cash Sale (Sale) – SuiteBundle and Refund on SuiteApp	110
Step 1: Charge a standalone Cash Sale	110
Step 2: Performing a Cash Refund – SuiteApp	110
Release Notes	112
Revision History	113

Introduction 
This guide is designed for merchants planning to use the Adyen SuiteApp for payment processing. It provides a detailed, step-by-step walkthrough for locating and installing the Adyen SuiteApp, configuring key components such as Payment Processing Profiles (PPP), and setting up end-to-end transaction processing workflows.

















Overview
The Adyen SuiteApp provides a fully integrated payment solution for NetSuite users. It connects your NetSuite account with Adyen’s payment gateway, allowing you to perform real-time payment actions within NetSuite; such as Authorization, Capture Authorization, and charging(Sale), Refund, Credit and online checkout experience.
Adyen Supported Payment Methods 
[Credit/Debit Cards](https://docs.adyen.com/plugins/netsuite/set-up-netsuite-customer-center#cards-payment-method-instance)
[ACH Direct Debit](https://docs.adyen.com/plugins/netsuite/set-up-netsuite-customer-center#ACH-direct-debit-instance)
[Local Payment method](https://docs.adyen.com/plugins/netsuite/set-up-netsuite-customer-center/#local-payment-method-hosted-checkout-payment-method-instance)
Alternate Payment Methods
[Klarna](https://docs.adyen.com/plugins/netsuite/set-up-netsuite-customer-center#klarna-payment-method-instance)

Supported NetSuite Flow 
NetSuite BackOffice
SuiteCommerce (SC) and SC My Account
NetSuite Payment Link on Invoice
Adyen Pay by Link on Sales Order, Customer Deposit and Invoice
Supported Business Processes  
E-commerce Orders authorized then captured
MOTO Orders authorized then captured
Reauthorization process with payment token 
E-commerce Orders charged upfront ([Deposit](https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/section_N1296349.html#Customer-Deposits))
MOTO Orders charged upfront ([Deposit](https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/section_N1296349.html#Customer-Deposits))
Online Payments for Invoices through [NetSuite Payment Link](https://docs.oracle.com/en/cloud/saas/netsuite/ns-online-help/chapter_162516600357.html#Payment-Link)
Adyen [Pay By Link](https://docs.google.com/document/d/1bqCuJWjhRYZynB3dYJQxkal4hBgl0LA2/edit?pli=1#heading=h.suz5ia8xsnzj) for Sales Order, Customer Deposit and Invoices 
Online Payments with [SuiteCommerce My Account](https://www.netsuite.com/portal/assets/pdf/ds-suitecommerce-myaccount.pdf)
Alternate Payment Method in SuiteCommerce Checkout Payment page and for Pay by Link.
3DS Secure 2.0 (This is for Payment Card & Payment Card Token Checkout flow only)


Native NetSuite Payment Operation Support 
Adyen is a certified SuitePayments plug-in, meaning payment processing is triggered as needed during transactions. The table below outlines the transactions and corresponding payment operations supported by the SuitePayments Bundle:

NetSuite Transaction Record 
Payment Operation
General Ledger Impact
Sales Order
Authorization
Void Authorization
Sale*
A non-posting transaction in NetSuite and does not impact the general ledger
Cash Sale
Capture Authorization
Sale
Debit: Undeposited Funds
Credit: Revenue 
Customer Payment
Sale
Debit: Undeposited Funds
Credit: Accounts Receivable 
*Customer Deposit
Sale
Debit: Undeposited Funds
Credit: Customer Liability 
Cash Refund
Refund
Debit: Revenue
Credit: Undeposited Funds
Customer Refund 
Pay By Ref 
Debit: Revenue
Credit: Undeposited Funds

When the payment operation is set to "Sale" on a Sales Order, NetSuite automatically records it as a Customer Deposit to ensure the correct general ledger impact.
