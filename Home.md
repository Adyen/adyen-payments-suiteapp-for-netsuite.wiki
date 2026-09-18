# Home

## Documentation feedback

Found something unclear, incorrect, or missing?

[![Provide Feedback](https://img.shields.io/badge/Provide%20Feedback%20for%20Document-Open%20Form-blue)](https://github.com/Adyen/adyen-payments-suiteapp-for-netsuite/issues/new?template=documentation-feedback.yml)

---



<!-- SUITEBUNDLE-MIGRATION-NOTICE -->

<table>
  <tr>
    <td width="45" valign="top">⚠️</td>
    <td>
      <strong>Important notice for existing Adyen SuiteBundle merchants</strong>
      <br><br>
      If you currently use the Adyen SuiteBundle, begin with the migration guide before configuring or processing new payments through the Adyen SuitePayments SuiteApp.
      <br><br>
      The guide explains how to prepare, configure and validate the SuiteApp, move new payment processing to the SuiteApp, complete existing SuiteBundle transactions and safely uninstall the SuiteBundle.
      <br><br>
      <strong><a href="SuiteBundle-Migration">Start the SuiteBundle to SuiteApp migration</a></strong>
    </td>
  </tr>
</table>

<!-- END-SUITEBUNDLE-MIGRATION-NOTICE -->

[Home](Home) · [Next: Admin Setup →](Admin-Setup)

# Adyen SuitePayments SuiteApp

## Admin and End User Guide

| Document detail | Value |
|---|---|
| Latest Release Version | 2.0.11 |
| Document Version | v.2 |

## Introduction

This guide is designed for merchants using the Adyen SuiteApp for payment processing. It covers installation, Payment Processing Profile configuration, payment methods and end-to-end transaction workflows.

## Supported payment methods

- Credit and debit cards
- ACH Direct Debit
- Local payment methods
- Alternate payment methods, including Klarna

## Supported NetSuite flows

- NetSuite Back Office
- SuiteCommerce and SuiteCommerce My Account
- NetSuite Payment Link on invoices
- Adyen Pay by Link on sales orders, customer deposits and invoices

## Supported business processes

- E-commerce and MOTO authorization followed by capture
- Reauthorization using payment tokens
- Upfront customer deposits
- Online invoice payments
- Pay by Link
- Alternate payment methods
- 3D Secure 2.0 for Payment Card and Payment Card Token checkout

## Native NetSuite payment operations

| NetSuite transaction | Payment operations | General ledger impact |
|---|---|---|
| Sales Order | Authorization, Void Authorization, Sale* | Non-posting; no general ledger impact |
| Cash Sale | Capture Authorization, Sale | Debit Undeposited Funds; credit Revenue |
| Customer Payment | Sale | Debit Undeposited Funds; credit Accounts Receivable |
| Customer Deposit | Sale | Debit Undeposited Funds; credit Customer Liability |
| Cash Refund | Refund | Debit Revenue; credit Undeposited Funds |
| Customer Refund | Pay By Ref | Debit Revenue; credit Undeposited Funds |

\* A Sale on a Sales Order is recorded by NetSuite as a Customer Deposit for the appropriate general ledger impact.

## Documentation sections

### [Administration](Admin-Setup)

- [Set up your Adyen Customer Area](Admin-Setup#setup-your-adyen-customer-area)
- [Set up your NetSuite Customer Account](Admin-Setup#setup-your-netsuite-customer-account)
- [Enable External Role Access for Adyen Scripts](Admin-Setup#enabling-external-role-access-for-adyen-scripts)
- [SuiteApp Upgrades](Admin-Setup#suite-app-upgrades)
- [Reauthorization](Admin-Setup#reauthorization)
- [Set up Payment Methods](Payment-Methods-and-3D-Secure#setup-payment-methods)
- [3D Secure for SuiteCommerce Websites](Payment-Methods-and-3D-Secure#set-up-3d-secure-for-suitecommerce-websites)
- [Set up Email Alerts](Email-Alerts-and-Pay-by-Link#setup-email-alerts)
- [Set up Pay by Link](Email-Alerts-and-Pay-by-Link#setup-pay-by-link-feature)
- [Set up In-person Payments](In-person-Payments-and-Admin-Migration#setup-in-person-payments)
- [Uninstall the SuiteApp](In-person-Payments-and-Admin-Migration#uninstalling-the-suiteapp)

### [End User Guide](End-User-Guide)

- [End User Guide Checklists](End-User-Guide)
- [Payment Instrument ON](Payment-Instrument-ON)
- [ACH Processing](ACH-Processing)
- [Payment Card Tokenization](Payment-Card-Tokenization)
- [Alternative Payments and Chargebacks](Alternative-Payments-and-Chargebacks)
- [Payment Instrument OFF](Payment-Instrument-OFF)
### [Reference](Release-Notes-and-Revision-History)

- [Release Notes and Revision History](Release-Notes-and-Revision-History)

---

[Home](Home) · [Next: Admin Setup →](Admin-Setup)
