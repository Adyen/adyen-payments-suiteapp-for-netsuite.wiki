# Home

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

- [Admin Setup](Admin-Setup) — Account prerequisites, credentials, webhooks, NetSuite features, installation and profiles.
- [Payment Methods and 3D Secure](Payment-Methods-and-3D-Secure) — Cards, ACH, alternate methods, token methods and 3D Secure.
- [Email Alerts and Pay by Link](Email-Alerts-and-Pay-by-Link) — Exceptions, notifications and Pay by Link configuration.
- [In-person Payments and Migration](In-person-Payments-and-Admin-Migration) — SCIS, terminals, device IDs and SuiteApp administration.

### [End User Guide](End-User-Guide)

- [End User Guide Checklists](End-User-Guide) — Payment Instrument ON/OFF workflow checklists.
- [Payment Instrument ON](Payment-Instrument-ON) — Back-office, SCA, My Account and Pay by Link processing.
- [ACH Processing](ACH-Processing) — ACH back-office and Pay by Link workflows.
- [Payment Card Tokenization](Payment-Card-Tokenization) — Token creation and transaction processing.
- [Alternative Payments and Chargebacks](Alternative-Payments-and-Chargebacks) — Klarna, Google Pay, AliPay and chargeback notifications.
- [Payment Instrument OFF](Payment-Instrument-OFF) — Legacy payment-method transaction workflows.
- [SuiteBundle Migration](SuiteBundle-Migration) — Processing SuiteBundle transactions through the SuiteApp.

### [Reference](Release-Notes-and-Revision-History)

- [Release Notes and Revision History](Release-Notes-and-Revision-History) — Release notes and revision history.
- [External References Review](External-References-Review) — External references retained for review.

---

[Home](Home) · [Next: Admin Setup →](Admin-Setup)
