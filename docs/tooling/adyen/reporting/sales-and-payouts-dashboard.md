---
title: "Sales to payouts dashboard"
description: "Learn how to use your Sales to payouts dashboard."
url: "https://docs.adyen.com/reporting/sales-and-payouts-dashboard"
source_url: "https://docs.adyen.com/reporting/sales-and-payouts-dashboard.md"
canonical: "https://docs.adyen.com/reporting/sales-and-payouts-dashboard"
last_modified: "2023-08-29T09:27:00+02:00"
language: "en"
---

# Sales to payouts dashboard

Learn how to use your Sales to payouts dashboard.

[View source](/reporting/sales-and-payouts-dashboard.md)

The Sales to payouts dashboard shows an overview of the balances in your Adyen account, your payout batches, and the details of all your sales. To view the dashboard in your [Customer Area](https://ca-test.adyen.com/):

1. Select **Balances** > **Sales to payouts** from the left navigation.\
   If you are in a [company account](/account/account-structure#company-account), you get a prompt to select a [merchant account](/account/account-structure#merchant-accounts).
2. Select a merchant account under **Suggested merchant accounts**.
3. Select a date range from the drop-down menu at the top right of the page.

Your Sales to payouts dashboard has two tabs with different information:

* [Sales](#sales)
* [Payouts](#payouts)

To download the information from the dashboard in `.csv` format instead, select the **Export** button.

## Sales

Select the **Sales** tab from the top to see the sales in the specified date range.

The summary at the top of the page shows the following sales amounts:

* **Sales**: The total amount of transactions with [status](/account/payments-lifecycle) of `SentForSettle` or `Settled`.
* **Refunds**: The total amount of transactions with status of `SentForRefund` or `Refunded`.
* **Sales - Refunds**: The **Sales** amount minus the **Refunds** amount.
* **Pending (incl. pending refunds)**: The total amount of transactions with status of `SentForSettle` or `SentForRefund`.

Below the summary are two charts. You can choose the time interval shown by selecting **Day**, **Week**, or **Month**.

[![](/images/8/1/0/e/2/810e29199c983fa4f65cb5f4f2e207f5594edef2-sales-dashboard-1.png)](/user/pages/docs/11.reporting/04.sales-and-payouts-dashboard/sales-dashboard-1.png)

### Sales history

The **Sales history** chart shows the total sales amount for each increment of time in the selected date range.

Each bar on the chart, depending on its color, indicates the amount that is **Pending**, **Ready for payout**, or **Paid out**. The key in the bottom right corner of the chart shows the colors and their corresponding statuses.

### Refunds history

The **Refunds history** chart shows the total refunds amount for each increment of time in the selected date range.

Each bar on the chart, depending on its color, indicates the amount that is **Pending**, **Refunded, ready for payout**, or **Refunded, paid out**. The key in the bottom right corner of the chart shows the colors and their corresponding statuses.

### Details

When you select the bar of a specific day, week, or month, you see the details.

In the example screenshot, the May 06 bar from the chart is selected. The **Details** section shows the following amounts for that day's batch:

* **BATCH**: The batch number that includes the day's sales.
* **STATUS**: Whether the batch had been paid out.
* **SALES**: The total sales amount.
* **SALES - REFUNDS**: The sales amount minus the refunds amount.

When you expand the details of a batch, you can see a breakdown of sales and refunds amounts from each payment method.

[![](/images/e/3/4/9/4/e349423cbdf86ec77567c1fc0af551c25418ce47-sales-dashboard-2.png)](/user/pages/docs/11.reporting/04.sales-and-payouts-dashboard/sales-dashboard-2.png)

## Payouts

[![](/images/d/4/c/e/9/d4ce9b234778dfe8de0835907ba7c2853acce283-payouts-dashboard-1.png)](/user/pages/docs/11.reporting/04.sales-and-payouts-dashboard/payouts-dashboard-1.png)

Select the **Payouts** tab from the top to see the payouts in the selected date range.

The summary at the top of the page shows the following numbers:

* **Sales**: The total amount of transactions with status of `Settled`.
* **Refunds**: The total amount of transactions with status of `Refunded`.
* **Cost of transactions**: The total costs for payment processing.
* **Adjustments**: The total cost of adjustments. For example chargebacks, deposit corrections, invoice deductions, and balance transfers.
* **Payout**: The amount that has been paid out to your bank account.

Below the summary is a chart that shows payouts. You can choose the increment of time represented by selecting **Day**, **Week**, or **Month**.

### Payout history

The **Payout history** chart shows the total payouts amount for each increment of time in the selected date range.

Each bar on the chart indicates the amount that had been paid out.

### Details

When you select the bar of a specific day, week, or month, you see the details.

In the example screenshot, the bar for May 08, 2020 is selected. The **Details** section shows the following amounts for the batch paid out on that day:

* **BATCH**: The batch number of the payout.
* **STATUS**: Whether the batch has been paid out.
* **SALES**: The total sales amount.
* **REFUNDS**: The total refunds amount.
* **COST**: The total transaction costs amount.
* **ADJUSTMENTS**: The total adjustments, such as chargebacks, deposit corrections, invoice deductions, and balance transfers.
* **PAYOUT**: The payout amount.

When you expand the details of the batch, you can see the breakdown of the adjustment amounts.

* To download the details of a batch in `.csv` format, select the download icon **in the row of the batch.
* To download a confirmation letter for the payout, select the text ****Download bank instruction letter**. The letter contains details that you can use to track the payout to your bank account.

[![](/images/3/3/a/1/0/33a109035c7c42cc2ed3c41e99c3a0e6f9a3257d-payouts-dashboard-2.png)](/user/pages/docs/11.reporting/04.sales-and-payouts-dashboard/payouts-dashboard-2.png)

## See also

* [Settlement reconciliation](/reporting/settlement-reconciliation)
* [Invoice reconciliation](/reporting/invoice-reconciliation)
* [Closing your fiscal period](/reporting/closing-your-fiscal-period)
