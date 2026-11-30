# Excel Dashboard Projects

Two interactive Excel dashboards explore different retail decisions. The coffee shop analysis identifies when stores sell the most items and which products drive revenue. The Vrinda Store analysis examines who buys, which marketplaces account for the most order activity, and how much of that activity reaches delivery.

## Coffee Shop | Sales and morning demand

![Coffee Shop dashboard showing hourly demand, store performance and product mix](Coffee%20Shop%20Dashboard/Coffee%20Shop%20Dashboard%20image.png)

From January through June 2023, three locations recorded **$698,812.33 in sales across 149,116 transactions**. They sold 214,470 items, averaging **$4.69 and 1.44 items per transaction**.

| Business question | Finding | Decision it informs |
| --- | --- | --- |
| When is demand highest? | Transactions from 8:00 through 10:59 accounted for 77,280 items, or 36.0% of units sold. The 10 o’clock hour led with 26,713 items. | Prioritize prep and staffing coverage across the three-hour morning peak. |
| Which products drive sales? | Coffee generated $269,952 and tea generated $196,406. Together they supplied 66.7% of revenue. Barista Espresso led individual product types at $91,406. | Start inventory planning with the leading categories and check espresso availability ahead of the morning rush. |
| Did one store dominate? | Hell’s Kitchen led at $236,511, followed by Astoria at $232,244 and Lower Manhattan at $230,057. The spread between first and third was under $6,500. | Compare transaction volume and spend per transaction before attributing the difference to store performance. |
| How did sales change? | June sales reached $166,486, more than twice January’s $81,678. February was the low point at $76,145. | Use the later months as a second planning baseline alongside the six-month average. |

**Explore the analysis.** Open the Dashboard tab to use the filters. The Pivot Tables tab summarizes transaction counts, item quantities and total bills from Sheet_1. Hourly demand uses the sum of quantities. Average spend uses total sales divided by transaction count. [Download the coffee shop workbook](Coffee%20Shop%20Dashboard/Coffee%20Shop%20Dashboard.xlsx)

## Vrinda Store | Customers, channels and fulfillment

![Vrinda Store dashboard showing monthly sales and orders, customer segments, states, channels and order status](Vrinda%20Store%20Dashboard/Vrinda%20Store%20Sales%20Dashboard%20image.png)

The 2022 workbook records **₹2,11,76,377 in order value across 31,047 order records**. March led on both measures with **₹19,28,066 and 2,819 records**.

| Business question | Finding | Decision it informs |
| --- | --- | --- |
| Who accounts for sales? | Women accounted for ₹1,35,62,773, or 64.0% of order value. By record count, adult women were the largest age–gender segment at 34.6% of all records. | Use adult women as a starting audience for a campaign test and measure conversion separately. |
| How concentrated are channels? | Amazon accounted for 35.5% of records, Myntra 23.4% and Flipkart 21.6%. Together they accounted for 80.4%, calculated before rounding. | Prioritize stock availability across those three marketplaces. |
| Where is order value highest? | Maharashtra led at ₹29,90,221, followed by Karnataka at ₹26,46,358 and Uttar Pradesh at ₹21,04,659. Together they contributed 36.6% of recorded value. | Use these states as the first comparison group for regional assortment planning. |
| Where do fulfillment exceptions occur? | The workbook classified 28,641 records as delivered (92.3%), 1,045 as returned, 844 as cancelled and 517 as refunded. Returns were the largest exception group. | Break returns down by channel and product category to identify where follow-up is warranted. |

**Explore the analysis.** Open Vrinda Store-Dashboard to filter the charts. The supporting PivotTables use the Amount and Order ID fields from the Vrinda Store sheet. Order value includes all statuses, so it measures booked value before fulfillment adjustments. Counts follow Excel’s Count of Order ID and can include multiple records for one order. [Download the Vrinda Store workbook](Vrinda%20Store%20Dashboard/Vrinda%20Store%20Data%20Analysis.xlsx)
