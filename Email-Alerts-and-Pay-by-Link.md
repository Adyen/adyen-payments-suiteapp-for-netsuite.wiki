# Email Alerts and Pay by Link

[← Previous: Payment Methods and 3D Secure](Payment-Methods-and-3D-Secure) · [Home](Home) · [Next: In-person Payments and Admin Migration →](In-person-Payments-and-Admin-Migration)

## Setup Email Alerts

Email alerts inform you of exceptional transactions that require additional attention from your side. You can set up email alerts for:

### Notification exceptions

Notification exceptions

In extremely rare scenarios, for example when a capture failed after we sent it to the bank/third-party processor, a payment status change cannot be reflected in NetSuite. To keep your NetSuite and Adyen back ends synchronized, you need to manually update the order in NetSuite.

Though extremely rare, these scenarios may happen, and taking the appropriate action can be valuable to your business processing.

To receive emails informing you when a transaction needs to be manually updated:

1. Log in to your NetSuite Account
2. Go to Transactions > Management > View Gateway Asynchronous Notifications.
3. In the top-right corner of the page, select Search, and then Create Saved Search.
4. In the Criteria tab, in the FILTER list:

    - Select Validate Postback Status and set it to any of: Accept.
    - Select Error and set it to: is not empty.
    - Select Date, and set it to the period for which you'd like to receive the alerts.
    - We recommend that you select on to: today.
5. Go to the Email tab:

    - In the Specific Recipients tab, enter the recipients for the scheduled emails.
    - Select the SEND EMAILS ACCORDING TO SCHEDULE checkbox.
    - In the Schedule tab, define the schedule for receiving the emails.
    - We recommend using DAILY EVENT, in combination with either Repeat every 1 day(s), or Repeat every weekday.
6. Select Save & Run.

### Payment Event exceptions

To receive emails informing you when a transaction was rejected:

1. Log in to your NetSuite Customer Center.
2. Go to Transactions > Management > View Payment Events.
3. In the top-right corner of the page, select Search, and then Create Saved Search.
4. In the Criteria tab, in the FILTER list:

    - Select Payment Event Result and set it to any of: Reject and Payment Hold.
    - Select Payment Event Date and set it to the period for which you'd like to receive the alerts.
5. Go to the Email tab:

    - In the Specific Recipients tab, enter the recipients for the scheduled emails.
    - Select the SEND EMAILS ACCORDING TO SCHEDULE checkbox.
    - In the Schedule tab, define the schedule for receiving the emails.
6. Select Save & Run.

## Setup Pay by Link feature

You can use the Pay by Link feature of Adyen in NetSuite to offer payment links as a payment method when you generate an invoice or sales order in NetSuite. A payment link is a URL that will take your customer to an Adyen-hosted payment page to make the payment. Follow the below steps to setup Pay By Link feature in NetSuite:

1. Create a Pay by Link Payment Method.
2. Configure Pay by Link in your Payment Processing Profile.
3. [Configure Pay by Link in Custom Preferences](#configure-pay-by-link-in-custom-preferences).
4. [Configure Pay by Link Record Configuration](#configure-pay-by-link-record-configuration).

### Configure Pay by Link in Custom Preferences

1. Go to Setup > Company > General Preferences.
2. Configure the following fields in the Custom Preferences tab:

Field Description

Pay by Link Test Mode Check this box to turn on test mode.

Generate Pay By link on Before Submit

Check this box if you want the Pay by Link payment URL to generate before you submit an invoice. Otherwise, the payment URL is generated after you submit.

Pay By Link : Payment Method 1

Select a payment method in a payment profile that uses Pay by Link.

Pay By Link: Payment Method 2

Select a payment method in a payment profile that uses Pay by Link.

Pay By Link: Payment Method 3

Select a payment method in a payment profile that uses Pay by Link.

### Configure Pay by Link Record Configuration

1. Go to Customization > Lists, Records & Fields > Record Types.
2. Find [ES] Adyen Pay by Link Config(Customrecord_esad_paybylink_cfg_app) and select

New Record in the same row.
3. Configure the following fields:

Field Description

Name Enter a name for this record.

Payment Processing profile Internal ID

Enter the record ID for the Payment Processing Profile (PPP).

To find the record ID:

1. Go to Setup > Accounting > Payment Processing Profiles.
2. Select View for the PPP you use for Pay by Link. The ID is the last number in the URL. For example, in the URL example.app.netsuite.com/app/setup/ creditcardsetup.nl?id=5, the ID is 5.

Subsidiary Select the subsidiary assigned to the PPP.

Adyen SuitePayment Config Select the SuitePayment Config ID.

To find the Config ID:

1. Go to Setup > Accounting > Payment Processing Profiles.
2. Select View for the PPP you use for Pay by Link.
3. Find the CONFIGURATION LINK and select Open Configuration. The ID is the last number in the URL. For example, in the URL example.app.netsuite.com/app/common/cust om/ custrecordentry.nl?rectype=311&id=39602, the ID is 39602.

---

## External references from the source document

> These are intentionally not clickable. They are marked red for review so the published Wiki keeps internal links only.

- 🔴 **EXTERNAL - source page 40:** Notification exceptions — `https://docs.adyen.com/plugins/netsuite/set-up-netsuite-customer-center/#notification-exceptions`
- 🔴 **EXTERNAL - source page 40:** Payment Event exceptions — `https://docs.adyen.com/plugins/netsuite/set-up-netsuite-customer-center/#payment-event-exceptions`
- 🔴 **EXTERNAL - source page 40:** capture failed — `https://docs.adyen.com/online-payments/capture#failed-capture`
- 🔴 **EXTERNAL - source page 42:** Pay by Link — `https://www.adyen.com/pay-by-link`
- 🔴 **EXTERNAL - source page 44:** NetSuite Chargeback Workflow Bundle — `https://docs.adyen.com/plugins/netsuite/set-up-netsuite-customer-center#step-1`
- 🔴 **EXTERNAL - source page 44:** point-of-sale network recommendations — `https://docs.adyen.com/point-of-sale/design-your-integration/network-and-connectivity/network-configuration`
- 🔴 **EXTERNAL - source page 44:** e280 — `https://docs.adyen.com/point-of-sale/user-manuals/e280-user-manual`
- 🔴 **EXTERNAL - source page 44:** e285 — `https://docs.adyen.com/point-of-sale/user-manuals/e285-user-manual`
- 🔴 **EXTERNAL - source page 44:** M400 — `https://docs.adyen.com/point-of-sale/user-manuals/m400-user-manual`
- 🔴 **EXTERNAL - source page 44:** P400 — `https://docs.adyen.com/point-of-sale/user-manuals/p400-plus-user-manual`
- 🔴 **EXTERNAL - source page 44:** V400c — `https://docs.adyen.com/point-of-sale/user-manuals/v400c-user-manual`
- 🔴 **EXTERNAL - source page 44:** V400m — `https://docs.adyen.com/point-of-sale/user-manuals/v400m-user-manual`
- 🔴 **EXTERNAL - source page 44:** Merchant — `https://docs.adyen.com/account/account-structure`

---

[← Previous: Payment Methods and 3D Secure](Payment-Methods-and-3D-Secure) · [Home](Home) · [Next: In-person Payments and Admin Migration →](In-person-Payments-and-Admin-Migration)
