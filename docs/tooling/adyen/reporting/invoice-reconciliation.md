---
title: "Invoice reconciliation guide"
description: "Learn how to reconcile your invoices with Adyen"
url: "https://docs.adyen.com/reporting/invoice-reconciliation"
source_url: "https://docs.adyen.com/reporting/invoice-reconciliation.md"
canonical: "https://docs.adyen.com/reporting/invoice-reconciliation"
last_modified: "2022-03-22T12:05:00+01:00"
language: "en"
---

# Invoice reconciliation guide

Learn how to reconcile your invoices with Adyen

[View source](/reporting/invoice-reconciliation.md)

Match the costs of your transactions to the items on your [Payment processing invoice from Adyen](/reporting/invoice-reconciliation/payment-processing-invoice).

To do this, you need:

* The [Payment accounting report](/reporting/invoice-reconciliation/payment-accounting-report) to see transaction costs associated with different payment statuses. To look at an entire month, generate an [Interactive payment accounting report](/reporting/invoice-reconciliation/payment-accounting-report/#interactive-payment-accounting-report). When you generate an Interactive payment accounting report, make sure you select the first day of the month until the first day of the next month, select `00:00:00` for both days, and select Central European Time.
* The invoice for the relevant month.

## Step 1: Identify settled transactions

A transaction that has been settled appears in four entries in the report, once with each of the following record types in the **Record Type** column:

* `Received`
* `Authorised`
* `SentForSettle`
* `Settled`

Learn more about the statuses from the [Payments lifecycle](/account/payments-lifecycle).

## Step 2: Determine processing fees

To see the transaction processing fees charged by Adyen, find entries with the **Record Type**: `Received` and `SentForRefund`.

See Adyen's processing fees in the following columns:

* **Processing Fee Currency**: The currency in which the fee is charged.
* **Processing Fee**: The amount of the fee.

Add the amounts from the **Processing Fee** column together. This is the total of processing fees that have been deducted from your payout.

## Step 3: Match processing fees to your invoice

In your invoice, under the **Specification of amounts already deducted from settlement** section, you can see the total processing fees as **Subtotal** in the **Processing Fees** table.

[![](/images/8/0/3/7/8/8037845107f02b5eaf4d410b15773372f29aabeb-invoice-rec-1.png)](/user/pages/docs/11.reporting/08.invoice-reconciliation/invoice-rec-1.png)

Look at the **Summary** section of your invoice.

[![](/images/9/0/0/d/a/900daba34d5c378bd5f1068d7c8600b798ea6460-summary-processing-fees.png)](/user/pages/docs/11.reporting/08.invoice-reconciliation/summary-processing-fees.png)

If the amount of total processing fees doesn't equal the amount in the **Processing Fees** line, then go to the **Specification of final calculation including discounts** section of the invoice.

[![](/user/pages/docs/11.reporting/08.invoice-reconciliation/invoice-rec-2.png)](/user/pages/docs/11.reporting/08.invoice-reconciliation/invoice-rec-2.png)

If you need to pay additional fees, you see additional lines in the table. For example, there can be additional lines showing processing fees from transactions settled by other acquirers and fees on transactions refused by [our risk engine](/risk-management/configure-standard-risk-rules).

## Step 4: Reconcile acquiring and payment method fees

Acquiring and payment method fees are charged only when a transaction reaches the `Settled` status. To see these fees in your report, find the transaction records with the **Record Type**: `Settled`.

See the amounts in the following columns:

* **Markup**: A fee paid for certain card payments or for currency conversion between processing currency and settlement currency. The fee amount depends on the type of card payment or currency conversion rates.
* **Scheme Fees**: A fee paid to the [card scheme](/get-started-with-adyen/adyen-glossary/#card-networks-or-card-schemes) for each payment transaction made with the card scheme. The fee amount is determined by the corresponding card scheme.
* **Interchange**: A fee paid to the [issuer](/get-started-with-adyen/adyen-glossary/#issuer-or-issuing-bank) for each payment transaction made via a [card network](/get-started-with-adyen/adyen-glossary/#card-networks-or-card-schemes). The interchange fee amount is determined by the corresponding card network. A further fee is deducted from the total by Adyen before paying into your merchant account.

Add all these amounts together for the total acquiring and payment method fees. On your invoice, this total and the itemized list of fees are under the section with the calculated amounts.

[![](/user/pages/docs/11.reporting/08.invoice-reconciliation/invoice-rec-3.png)](/user/pages/docs/11.reporting/08.invoice-reconciliation/invoice-rec-3.png)

### Payment method fees discrepancy

If the amount in the one of the **Payment Method Fees** lines under the **Specification of final calculation including discounts** section does not equal the amount in the corresponding line under **Specification of amounts already deducted from settlement**, it may be due to a rounding difference. For example:

* The commission markup for a payment method is 0.5%.
* You process 100 transactions, each with an amount of USD 1.00.

The amount in the line under **Specification of amounts already deducted from settlement** is calculated for each transaction: 100 x (USD 1.00 x 0.5%) = USD 0.00.\
The amount in the line under **Specification of final calculation including discounts** is calculated for the aggregated transaction amount (100 x USD 1.00) x 0.5% = USD 0.50.

## Step 5: Determine your amount due

The **Amount due** line under the **Summary** section of your invoice equals the costs calculated at the end of the month minus the already deducted amount. Your **Amount due** will be added or deducted from your next payout and will be an [Invoice deduction entry](/reporting/settlement-reconciliation/transaction-level/settlement-details-report#invoice-deductions) in the corresponding Settlement details report.

## See also

* [Settlement reconciliation](/reporting/)
* [Closing your fiscal period](/reporting/)
