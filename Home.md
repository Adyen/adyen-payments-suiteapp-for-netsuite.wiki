<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-c1b2f308-7fff-1978-5431-16b728f9d06c">
# Admin and End User Guide

## Adyen SuitePayments SuiteApp



<br /><p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;padding:3pt 0pt 0pt 0pt;"><br /></p><p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;"><br /></p><p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;"><br /></p><p dir="ltr" style="line-height:1.3800000000000001;margin-top:0pt;margin-bottom:0pt;"><span style="font-size:30pt;font-family:Arial,sans-serif;color:#000000;background-color:transparent;font-weight:700;font-style:normal;font-variant:normal;text-decoration:none;vertical-align:baseline;white-space:pre;white-space:pre-wrap;"></span></p><br /><br /><br /><br /><br /><div dir="ltr" style="margin-left:0pt;" align="left">
Plug-in Release Version: | 2.1
-- | --
Date: | Month XX, 2026
Document Version: | v.2




## Introduction 
This guide is designed for merchants planning to use the Adyen SuiteApp for payment processing. It provides a detailed, step-by-step walkthrough for locating and installing the Adyen SuiteApp, configuring key components such as Payment Processing Profiles (PPP), and setting up end-to-end transaction processing workflows.

















## Overview
The Adyen SuiteApp provides a fully integrated payment solution for NetSuite users. It connects your NetSuite account with Adyen’s payment gateway, allowing you to perform real-time payment actions within NetSuite; such as Authorization, Capture Authorization, and charging(Sale), Refund, Credit and online checkout experience.


### Adyen Supported Payment Methods 
[Credit/Debit Cards](https://docs.adyen.com/plugins/netsuite/set-up-netsuite-customer-center#cards-payment-method-instance)

[ACH Direct Debit](https://docs.adyen.com/plugins/netsuite/set-up-netsuite-customer-center#ACH-direct-debit-instance)

[Local Payment method](https://docs.adyen.com/plugins/netsuite/set-up-netsuite-customer-center/#local-payment-method-hosted-checkout-payment-method-instance)

Alternate Payment Methods [Klarna](https://docs.adyen.com/plugins/netsuite/set-up-netsuite-customer-center#klarna-payment-method-instance)


### Supported NetSuite Flow 
NetSuite BackOffice
SuiteCommerce (SC) and SC My Account
NetSuite Payment Link on Invoice
Adyen Pay by Link on Sales Order, Customer Deposit and Invoice


### Supported Business Processes  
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



### Native NetSuite Payment Operation Support 

Adyen is a certified SuitePayments plug-in, meaning payment processing is triggered as needed during transactions. The table below outlines the transactions and corresponding payment operations supported by the SuitePayments Bundle:

<meta charset="utf-8"><b style="font-weight:normal;" id="docs-internal-guid-226c7127-7fff-2c6c-3028-a15befeb5436"><div dir="ltr" style="margin-left:0.75pt;" align="left">
NetSuite Transaction Record | Payment Operation | General Ledger Impact
-- | -- | --
Sales Order | AuthorizationVoid AuthorizationSale* | A non-posting transaction in NetSuite and does not impact the general ledger
Cash Sale | Capture AuthorizationSale | Debit: Undeposited FundsCredit: Revenue
Customer Payment | Sale | Debit: Undeposited FundsCredit: Accounts Receivable
*Customer Deposit | Sale | Debit: Undeposited FundsCredit: Customer Liability
Cash Refund | Refund | Debit: RevenueCredit: Undeposited Funds
Customer Refund | Pay By Ref | Debit: RevenueCredit: Undeposited Funds

</div></b>
