# Chapter 05: Inventory Recording System

[Back to main page](../README.md)

**Inventory** = goods a shop keeps for sale <sub>(বিক্রির জন্য দোকানে রাখা মাল)</sub>

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#fff", "primaryTextColor": "#111", "primaryBorderColor": "#555", "lineColor": "#777"}}}%%
flowchart TD
    A["Inventory Recording System"] --> B["1. Perpetual<br>(for final)"]
    A --> C["2. Periodic<br>(covered in midterm)"]
```

## Perpetual Inventory System

- Stock is updated instantly
- It is recorded after every purchase and sale
- Real-time update <sub>(সাথে সাথে হিসাব হয়, তাই প্রতিদিনই update পাওয়া যায়)</sub>

## Periodic Inventory System

- Stock is counted later (for example, monthly or yearly)
- It is recorded at the end of the period
- It is not updated after every purchase and sale <sub>(নির্দিষ্ট সময় পরপর হিসাব হয়, তাই update জানতে অপেক্ষা করতে হয়)</sub>

## Perpetual vs Periodic ***

| Perpetual | Periodic |
|:---|:---|
| Recorded after every purchase and sale | Recorded at the end of the period |
| Stock is known at any time | Stock is known only after counting |
| High cost | Low cost |
| Suitable for a large business | Suitable for a small business |
| Ex: Supermarket (Prince Bazar) | Ex: Small grocery shop |

## FOB = Free on Board **

It decides who pays the delivery cost and when ownership of the goods passes from the seller to the buyer.

### FOB Shipping Point: the buyer pays the delivery cost

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#fff", "primaryTextColor": "#111", "primaryBorderColor": "#555", "lineColor": "#777"}}}%%
flowchart LR
    A["Shop<br>(Seller)"] --> B(["Now it is<br>the buyer's"]) --> C["Courier"] --> D["House<br>(Buyer)"]
```

<sub>দোকান থেকে বের হলেই মাল ক্রেতার হয়ে যায়, তাই ভাড়া ক্রেতা দেয়।</sub>

### FOB Destination: the seller pays the delivery cost

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#fff", "primaryTextColor": "#111", "primaryBorderColor": "#555", "lineColor": "#777"}}}%%
flowchart LR
    A["Shop<br>(Seller)"] --> C["Courier"] --> B(["Now it is<br>the buyer's"]) --> D["House<br>(Buyer)"]
```

<sub>বাসায় পৌঁছানোর পর মাল ক্রেতার হয়, তাই ভাড়া বিক্রেতা দেয়।</sub>

## Credit Term

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#fff", "primaryTextColor": "#111", "primaryBorderColor": "#555", "lineColor": "#777"}}}%%
flowchart TD
    T["Credit term:<br>2/10, n/30"]
    T -- "2" --> A["Discount rate<br>= 2%"]
    T -- "10" --> B["Discount period<br>= 10 days"]
    T -- "n" --> C["Net<br>(full amount)"]
    T -- "30" --> D["30 days"]
    C --> E["Deadline"]
    D --> E
```

**Meaning:** Pay within 10 days and get a 2% discount. If not, pay the full amount within 30 days.

<sub>যার কাছ থেকে বাকিতে মাল কেনা হয়, credit term সে-ই বলে দেয়।</sub>

## Before writing the journal

| Inventory (asset) | Entry |
|:---|:---|
| ↑ Increase | Debit |
| ↓ Decrease | Credit |

<sub>১. বই, ঘড়ি, কাপড়, বিক্রির মাল যা-ই হোক, journal-এ তার নাম হবে Inventory।</sub><br>
<sub>২. প্রশ্নে কার বইয়ে (কোন ব্যবসার) entry দিতে বলা হয়েছে, সেটা আগে দেখে নিতে হবে।</sub>

## Problem 1: Kern's Book Warehouse

Credit terms to all customers: 2/10, n/30. Inventory at the end of May: $1,800.

| Date | Transaction |
|:---|:---|
| June&nbsp;1 | Bought books on account from Binsfeld, $1,600, FOB destination, 2/10, n/30. Freight $50 was paid by the responsible party |
| June&nbsp;3 | Sold books on account to Reading Rainbow, $2,500. Cost $1,440 |
| June&nbsp;6 | Received $100 credit for books returned to Binsfeld |
| June&nbsp;9 | Paid Binsfeld in full, less discount |
| June&nbsp;15 | Received full payment from Reading Rainbow |
| June&nbsp;17 | Sold books on account to Rapp Books, $1,800. Cost $1,080 |
| June&nbsp;20 | Bought books on account from McGinn, $1,800, FOB destination, 2/15, n/30. Freight $60 was paid by the responsible party |
| June&nbsp;24 | Received full payment from Rapp Books |
| June&nbsp;26 | Paid McGinn in full, less discount |
| June&nbsp;28 | Sold books on account to Baeten, $1,600. Cost $970 |
| June&nbsp;30 | Gave Baeten $120 credit for returned books. Cost $72 |

**Required:** Journalize the transactions using a perpetual inventory system.

### Answer

<p align="center"><b>Kern's Book Warehouse</b><br>Journal<br>(Perpetual Inventory System)</p>

<table align="center">
<thead><tr><th>Date</th><th>Account Titles and Explanation</th><th>Ref</th><th>Debit</th><th>Credit</th></tr></thead>
<tbody>
<tr valign="top">
<td>June 1</td>
<td>Inventory<br>&emsp;&emsp;Accounts&nbsp;Payable<br><ins>[Purchased books on account]</ins></td>
<td></td>
<td align="right">1,600</td>
<td align="right"><br>1,600</td>
</tr>
<tr valign="top">
<td>June 3</td>
<td>(i)&nbsp;Accounts&nbsp;Receivable<br>&emsp;&emsp;Sales&nbsp;Revenue<br>(ii)&nbsp;Cost&nbsp;of&nbsp;Goods&nbsp;Sold<br>&emsp;&emsp;Inventory<br><ins>[Sold books on account]</ins></td>
<td></td>
<td align="right">2,500<br><br>1,440</td>
<td align="right"><br>2,500<br><br>1,440</td>
</tr>
<tr valign="top">
<td>June 6</td>
<td>Accounts&nbsp;Payable<br>&emsp;&emsp;Inventory<br><ins>[To record books returned]</ins></td>
<td></td>
<td align="right">100</td>
<td align="right"><br>100</td>
</tr>
<tr valign="top">
<td>June 9</td>
<td>Accounts&nbsp;Payable<br>&emsp;&emsp;Cash<br>&emsp;&emsp;Inventory<br><ins>[To record payment within discount period]</ins></td>
<td></td>
<td align="right">1,500</td>
<td align="right"><br>1,470<br>30</td>
</tr>
<tr valign="top">
<td>June 15</td>
<td>Cash<br>&emsp;&emsp;Accounts&nbsp;Receivable<br><ins>[To record cash received]</ins></td>
<td></td>
<td align="right">2,500</td>
<td align="right"><br>2,500</td>
</tr>
<tr valign="top">
<td>June 17</td>
<td>(i)&nbsp;Accounts&nbsp;Receivable<br>&emsp;&emsp;Sales&nbsp;Revenue<br>(ii)&nbsp;Cost&nbsp;of&nbsp;Goods&nbsp;Sold<br>&emsp;&emsp;Inventory<br><ins>[Sold books on account]</ins></td>
<td></td>
<td align="right">1,800<br><br>1,080</td>
<td align="right"><br>1,800<br><br>1,080</td>
</tr>
<tr valign="top">
<td>June 20</td>
<td>Inventory<br>&emsp;&emsp;Accounts&nbsp;Payable<br><ins>[Purchased books on account]</ins></td>
<td></td>
<td align="right">1,800</td>
<td align="right"><br>1,800</td>
</tr>
<tr valign="top">
<td>June 24</td>
<td>Cash<br>Sales&nbsp;Discounts<br>&emsp;&emsp;Accounts&nbsp;Receivable<br><ins>[To record cash received within discount period]</ins></td>
<td></td>
<td align="right">1,764<br>36</td>
<td align="right"><br><br>1,800</td>
</tr>
<tr valign="top">
<td>June 26</td>
<td>Accounts&nbsp;Payable<br>&emsp;&emsp;Cash<br>&emsp;&emsp;Inventory<br><ins>[To record payment within discount period]</ins></td>
<td></td>
<td align="right">1,800</td>
<td align="right"><br>1,764<br>36</td>
</tr>
<tr valign="top">
<td>June 28</td>
<td>(i)&nbsp;Accounts&nbsp;Receivable<br>&emsp;&emsp;Sales&nbsp;Revenue<br>(ii)&nbsp;Cost&nbsp;of&nbsp;Goods&nbsp;Sold<br>&emsp;&emsp;Inventory<br><ins>[Sold books on account]</ins></td>
<td></td>
<td align="right">1,600<br><br>970</td>
<td align="right"><br>1,600<br><br>970</td>
</tr>
<tr valign="top">
<td>June 30</td>
<td>(i)&nbsp;Sales&nbsp;Returns&nbsp;and&nbsp;Allowances<br>&emsp;&emsp;Accounts&nbsp;Receivable<br>(ii)&nbsp;Inventory<br>&emsp;&emsp;Cost&nbsp;of&nbsp;Goods&nbsp;Sold<br><ins>[To record sales return]</ins></td>
<td></td>
<td align="right">120<br><br>72</td>
<td align="right"><br>120<br><br>72</td>
</tr>
</tbody>
</table>

## Problem 2: Renner Hardware Store

Opening balances: Cash $5,000, Owner's Capital $5,000.

| Date | Transaction |
|:---|:---|
| May&nbsp;1 | Bought merchandise on account from Braun's, $4,200, 2/10, n/30 |
| May&nbsp;2 | Sold merchandise on account $2,100, 1/10, n/30. Cost $1,300 |
| May&nbsp;5 | Received $300 credit from Braun's for returned merchandise |
| May&nbsp;9 | Received full payment, less discount, for the May 2 sale |
| May&nbsp;10 | Paid Braun's in full, less discount |
| May&nbsp;11 | Bought supplies for cash $400 |
| May&nbsp;12 | Bought merchandise for cash $1,400 |
| May&nbsp;15 | Received a $150 refund for poor quality merchandise bought for cash |
| May&nbsp;17 | Bought merchandise from Valley, $1,300, FOB shipping point, 2/10, n/30 |
| May&nbsp;19 | Paid $130 freight on the May 17 purchase |
| May&nbsp;24 | Sold merchandise for cash $3,200. Cost $2,000 |
| May&nbsp;25 | Bought merchandise from Lumley, $620, FOB destination, 2/10, n/30 |
| May&nbsp;27 | Paid Valley in full, less discount |
| May&nbsp;29 | Refunded $70 to cash customers for defective merchandise. Its value was $30 |
| May&nbsp;31 | Sold merchandise on account $1,000, n/30. Cost $560 |

**Required:** Journalize the transactions using a perpetual inventory system, and prepare an income statement up to gross profit.

### Answer

<p align="center"><b>Renner Hardware Store</b><br>Journal<br>(Perpetual Inventory System)</p>

<table align="center">
<thead><tr><th>Date</th><th>Account Titles and Explanation</th><th>Ref</th><th>Debit</th><th>Credit</th></tr></thead>
<tbody>
<tr valign="top">
<td>May 1</td>
<td>Inventory<br>&emsp;&emsp;Accounts&nbsp;Payable<br><ins>[Purchased merchandise on account]</ins></td>
<td></td>
<td align="right">4,200</td>
<td align="right"><br>4,200</td>
</tr>
<tr valign="top">
<td>May 2</td>
<td>(i)&nbsp;Accounts&nbsp;Receivable<br>&emsp;&emsp;Sales&nbsp;Revenue<br>(ii)&nbsp;Cost&nbsp;of&nbsp;Goods&nbsp;Sold<br>&emsp;&emsp;Inventory<br><ins>[Sold merchandise on account]</ins></td>
<td></td>
<td align="right">2,100<br><br>1,300</td>
<td align="right"><br>2,100<br><br>1,300</td>
</tr>
<tr valign="top">
<td>May 5</td>
<td>Accounts&nbsp;Payable<br>&emsp;&emsp;Inventory<br><ins>[To record merchandise returned]</ins></td>
<td></td>
<td align="right">300</td>
<td align="right"><br>300</td>
</tr>
<tr valign="top">
<td>May 9</td>
<td>Cash<br>Sales&nbsp;Discounts<br>&emsp;&emsp;Accounts&nbsp;Receivable<br><ins>[To record cash received within discount period]</ins></td>
<td></td>
<td align="right">2,079<br>21</td>
<td align="right"><br><br>2,100</td>
</tr>
<tr valign="top">
<td>May 10</td>
<td>Accounts&nbsp;Payable<br>&emsp;&emsp;Cash<br>&emsp;&emsp;Inventory<br><ins>[To record payment within discount period]</ins></td>
<td></td>
<td align="right">3,900</td>
<td align="right"><br>3,822<br>78</td>
</tr>
<tr valign="top">
<td>May 11</td>
<td>Supplies<br>&emsp;&emsp;Cash<br><ins>[Purchased supplies for cash]</ins></td>
<td></td>
<td align="right">400</td>
<td align="right"><br>400</td>
</tr>
<tr valign="top">
<td>May 12</td>
<td>Inventory<br>&emsp;&emsp;Cash<br><ins>[Purchased merchandise for cash]</ins></td>
<td></td>
<td align="right">1,400</td>
<td align="right"><br>1,400</td>
</tr>
<tr valign="top">
<td>May 15</td>
<td>Cash<br>&emsp;&emsp;Inventory<br><ins>[To record refund for poor quality merchandise]</ins></td>
<td></td>
<td align="right">150</td>
<td align="right"><br>150</td>
</tr>
<tr valign="top">
<td>May 17</td>
<td>Inventory<br>&emsp;&emsp;Accounts&nbsp;Payable<br><ins>[Purchased merchandise on account]</ins></td>
<td></td>
<td align="right">1,300</td>
<td align="right"><br>1,300</td>
</tr>
<tr valign="top">
<td>May 19</td>
<td>Inventory<br>&emsp;&emsp;Cash<br><ins>[To record freight paid]</ins></td>
<td></td>
<td align="right">130</td>
<td align="right"><br>130</td>
</tr>
<tr valign="top">
<td>May 24</td>
<td>(i)&nbsp;Cash<br>&emsp;&emsp;Sales&nbsp;Revenue<br>(ii)&nbsp;Cost&nbsp;of&nbsp;Goods&nbsp;Sold<br>&emsp;&emsp;Inventory<br><ins>[Sold merchandise for cash]</ins></td>
<td></td>
<td align="right">3,200<br><br>2,000</td>
<td align="right"><br>3,200<br><br>2,000</td>
</tr>
<tr valign="top">
<td>May 25</td>
<td>Inventory<br>&emsp;&emsp;Accounts&nbsp;Payable<br><ins>[Purchased merchandise on account]</ins></td>
<td></td>
<td align="right">620</td>
<td align="right"><br>620</td>
</tr>
<tr valign="top">
<td>May 27</td>
<td>Accounts&nbsp;Payable<br>&emsp;&emsp;Cash<br>&emsp;&emsp;Inventory<br><ins>[To record payment within discount period]</ins></td>
<td></td>
<td align="right">1,300</td>
<td align="right"><br>1,274<br>26</td>
</tr>
<tr valign="top">
<td>May 29</td>
<td>(i)&nbsp;Sales&nbsp;Returns&nbsp;and&nbsp;Allowances<br>&emsp;&emsp;Cash<br>(ii)&nbsp;Inventory<br>&emsp;&emsp;Cost&nbsp;of&nbsp;Goods&nbsp;Sold<br><ins>[To record refund to cash customers]</ins></td>
<td></td>
<td align="right">70<br><br>30</td>
<td align="right"><br>70<br><br>30</td>
</tr>
<tr valign="top">
<td>May 31</td>
<td>(i)&nbsp;Accounts&nbsp;Receivable<br>&emsp;&emsp;Sales&nbsp;Revenue<br>(ii)&nbsp;Cost&nbsp;of&nbsp;Goods&nbsp;Sold<br>&emsp;&emsp;Inventory<br><ins>[Sold merchandise on account]</ins></td>
<td></td>
<td align="right">1,000<br><br>560</td>
<td align="right"><br>1,000<br><br>560</td>
</tr>
</tbody>
</table>

### Income Statement up to Gross Profit

<p align="center"><b>Renner Hardware Store</b><br>Income Statement (Partial)<br>For the month ended May 31, 2017</p>

<table align="center">
<thead><tr><th>Particulars</th><th>Tk</th><th>Tk</th></tr></thead>
<tbody>
<tr valign="top">
<td nowrap>Sales Revenue<br>Less: Sales Returns and Allowances<br>Less: Sales Discounts<br>&emsp;&emsp;Net Sales</td>
<td align="right">6,300<br>(70)<br><ins>(21)</ins></td>
<td align="right"><br><br><br>6,209</td>
</tr>
<tr valign="top">
<td nowrap>Less: Cost of Goods Sold</td>
<td align="right"></td>
<td align="right"><ins>(3,830)</ins></td>
</tr>
<tr>
<td><b>Gross Profit</b></td>
<td align="right"></td>
<td align="right"><b><ins>2,379</ins></b></td>
</tr>
</tbody>
</table>

## Problem 3: Yolanda's Discorama

Opening balances: Cash $1,800, Inventory $2,500, Owner's Capital $4,300.

| Date | Transaction |
|:---|:---|
| Apr&nbsp;5 | Bought golf discs, bags and other inventory on account from Mumford, $1,200, FOB shipping point, 2/10, n/60 |
| Apr&nbsp;7 | Paid $50 freight on the Mumford purchase |
| Apr&nbsp;9 | Received $100 credit from Mumford for returned merchandise |
| Apr&nbsp;10 | Sold merchandise on account $900, n/30. Cost $540 |
| Apr&nbsp;12 | Bought shirts and accessories on account from Saucer, $670, 1/10, n/30 |
| Apr&nbsp;14 | Paid Mumford in full, less discount |
| Apr&nbsp;17 | Received $70 credit from Saucer for returned merchandise |
| Apr&nbsp;20 | Sold on account $610, n/30. Cost $370 |
| Apr&nbsp;21 | Paid Saucer in full, less discount |
| Apr&nbsp;27 | Gave customers a $20 allowance for flawed clothing |
| Apr&nbsp;30 | Received $900 from customers on account |

**Required:** Journalize the transactions using a perpetual inventory system, and prepare a trial balance.

### Answer

<p align="center"><b>Yolanda's Discorama</b><br>Journal<br>(Perpetual Inventory System)</p>

<table align="center">
<thead><tr><th>Date</th><th>Account Titles and Explanation</th><th>Ref</th><th>Debit</th><th>Credit</th></tr></thead>
<tbody>
<tr valign="top">
<td>April 5</td>
<td>Inventory<br>&emsp;&emsp;Accounts&nbsp;Payable<br><ins>[Purchased golf discs, bags and others on account]</ins></td>
<td></td>
<td align="right">1,200</td>
<td align="right"><br>1,200</td>
</tr>
<tr valign="top">
<td>April 7</td>
<td>Inventory<br>&emsp;&emsp;Cash<br><ins>[To record freight paid on Mumford purchase]</ins></td>
<td></td>
<td align="right">50</td>
<td align="right"><br>50</td>
</tr>
<tr valign="top">
<td>April 9</td>
<td>Accounts&nbsp;Payable<br>&emsp;&emsp;Inventory<br><ins>[To record merchandise returned]</ins></td>
<td></td>
<td align="right">100</td>
<td align="right"><br>100</td>
</tr>
<tr valign="top">
<td>April 10</td>
<td>(i)&nbsp;Accounts&nbsp;Receivable<br>&emsp;&emsp;Sales&nbsp;Revenue<br>(ii)&nbsp;Cost&nbsp;of&nbsp;Goods&nbsp;Sold<br>&emsp;&emsp;Inventory<br><ins>[Sold merchandise on account]</ins></td>
<td></td>
<td align="right">900<br><br>540</td>
<td align="right"><br>900<br><br>540</td>
</tr>
<tr valign="top">
<td>April 12</td>
<td>Inventory<br>&emsp;&emsp;Accounts&nbsp;Payable<br><ins>[Purchased shirts and accessories on account]</ins></td>
<td></td>
<td align="right">670</td>
<td align="right"><br>670</td>
</tr>
<tr valign="top">
<td>April 14</td>
<td>Accounts&nbsp;Payable<br>&emsp;&emsp;Cash<br>&emsp;&emsp;Inventory<br><ins>[To record payment within discount period]</ins></td>
<td></td>
<td align="right">1,100</td>
<td align="right"><br>1,078<br>22</td>
</tr>
<tr valign="top">
<td>April 17</td>
<td>Accounts&nbsp;Payable<br>&emsp;&emsp;Inventory<br><ins>[To record merchandise returned]</ins></td>
<td></td>
<td align="right">70</td>
<td align="right"><br>70</td>
</tr>
<tr valign="top">
<td>April 20</td>
<td>(i)&nbsp;Accounts&nbsp;Receivable<br>&emsp;&emsp;Sales&nbsp;Revenue<br>(ii)&nbsp;Cost&nbsp;of&nbsp;Goods&nbsp;Sold<br>&emsp;&emsp;Inventory<br><ins>[Sold merchandise on account]</ins></td>
<td></td>
<td align="right">610<br><br>370</td>
<td align="right"><br>610<br><br>370</td>
</tr>
<tr valign="top">
<td>April 21</td>
<td>Accounts&nbsp;Payable<br>&emsp;&emsp;Cash<br>&emsp;&emsp;Inventory<br><ins>[To record payment within discount period]</ins></td>
<td></td>
<td align="right">600</td>
<td align="right"><br>594<br>6</td>
</tr>
<tr valign="top">
<td>April 27</td>
<td>Sales&nbsp;Returns&nbsp;and&nbsp;Allowances<br>&emsp;&emsp;Accounts&nbsp;Receivable<br><ins>[To record allowance to customers]</ins></td>
<td></td>
<td align="right">20</td>
<td align="right"><br>20</td>
</tr>
<tr valign="top">
<td>April 30</td>
<td>Cash<br>&emsp;&emsp;Accounts&nbsp;Receivable<br><ins>[To record cash received from customers]</ins></td>
<td></td>
<td align="right">900</td>
<td align="right"><br>900</td>
</tr>
</tbody>
</table>

### Trial Balance

<div align="center">

<b>Yolanda's Discorama</b><br>Trial Balance<br>April 30, 2017

| SL No | Account Titles | Ref | Debit | Credit |
|:---|:---|:---|---:|---:|
| 1. | Cash | | 978 |  |
| 2. | Accounts Receivable | | 590 |  |
| 3. | Inventory | | 3,312 |  |
| 4. | Owner's Capital | | | 4,300 |
| 5. | Sales Revenue | | | 1,510 |
| 6. | Sales Returns and Allowances | | 20 |  |
| 7. | Cost of Goods Sold | | 910 |  |
|  | **Total** | | **<ins>5,810</ins>** | **<ins>5,810</ins>** |

</div>

## Problem 4: Shapla Book Distributors (Class Test 02)

Full marks 7.5, time 30 minutes. Credit terms to all customers: 2/10, n/30. Inventory at the end of May: $2,000.

| Date | Transaction |
|:---|:---|
| June&nbsp;1 | Bought books on account from Sopan, $1,800, FOB shipping point, 2/10, n/30. Freight $60 was paid by the responsible party |
| June&nbsp;3 | Sold books on account to Pathak Library, $2,700, FOB destination. Cost $1,620 |
| June&nbsp;4 | Gave Pathak Library $100 credit for returned books. Cost $60 |
| June&nbsp;6 | Received $150 credit for books returned to Sopan |
| June&nbsp;9 | Paid Sopan in full |
| June&nbsp;12 | Received cash in full from Pathak Library |
| June&nbsp;17 | Sold books on account to Alo Book Corner, $2,000. Cost $1,200 |
| June&nbsp;20 | Bought books on account from Prothoma, $1,600, FOB destination, 1/15, n/30 |
| June&nbsp;24 | Received full payment from Alo Book Corner, less discount |
| June&nbsp;26 | Paid Prothoma in full |

**Required:** Journalize the transactions using a perpetual inventory system.

### Answer

<p align="center"><b>Shapla Book Distributors</b><br>Journal<br>(Perpetual Inventory System)</p>

<table align="center">
<thead><tr><th>Date</th><th>Account Titles and Explanation</th><th>Ref</th><th>Debit</th><th>Credit</th></tr></thead>
<tbody>
<tr valign="top">
<td>June 1</td>
<td>(i)&nbsp;Inventory<br>&emsp;&emsp;Accounts&nbsp;Payable<br>(ii)&nbsp;Inventory<br>&emsp;&emsp;Cash<br><ins>[Purchased books on account]</ins></td>
<td></td>
<td align="right">1,800<br><br>60</td>
<td align="right"><br>1,800<br><br>60</td>
</tr>
<tr valign="top">
<td>June 3</td>
<td>(i)&nbsp;Accounts&nbsp;Receivable<br>&emsp;&emsp;Sales&nbsp;Revenue<br>(ii)&nbsp;Cost&nbsp;of&nbsp;Goods&nbsp;Sold<br>&emsp;&emsp;Inventory<br><ins>[Sold books on account]</ins></td>
<td></td>
<td align="right">2,700<br><br>1,620</td>
<td align="right"><br>2,700<br><br>1,620</td>
</tr>
<tr valign="top">
<td>June 4</td>
<td>(i)&nbsp;Sales&nbsp;Returns&nbsp;and&nbsp;Allowances<br>&emsp;&emsp;Accounts&nbsp;Receivable<br>(ii)&nbsp;Inventory<br>&emsp;&emsp;Cost&nbsp;of&nbsp;Goods&nbsp;Sold<br><ins>[To record sales return]</ins></td>
<td></td>
<td align="right">100<br><br>60</td>
<td align="right"><br>100<br><br>60</td>
</tr>
<tr valign="top">
<td>June 6</td>
<td>Accounts&nbsp;Payable<br>&emsp;&emsp;Inventory<br><ins>[To record books returned]</ins></td>
<td></td>
<td align="right">150</td>
<td align="right"><br>150</td>
</tr>
<tr valign="top">
<td>June 9</td>
<td>Accounts&nbsp;Payable<br>&emsp;&emsp;Cash<br>&emsp;&emsp;Inventory<br><ins>[To record payment within discount period]</ins></td>
<td></td>
<td align="right">1,650</td>
<td align="right"><br>1,617<br>33</td>
</tr>
<tr valign="top">
<td>June 12</td>
<td>Cash<br>Sales&nbsp;Discounts<br>&emsp;&emsp;Accounts&nbsp;Receivable<br><ins>[To record cash received within discount period]</ins></td>
<td></td>
<td align="right">2,548<br>52</td>
<td align="right"><br><br>2,600</td>
</tr>
<tr valign="top">
<td>June 17</td>
<td>(i)&nbsp;Accounts&nbsp;Receivable<br>&emsp;&emsp;Sales&nbsp;Revenue<br>(ii)&nbsp;Cost&nbsp;of&nbsp;Goods&nbsp;Sold<br>&emsp;&emsp;Inventory<br><ins>[Sold books on account]</ins></td>
<td></td>
<td align="right">2,000<br><br>1,200</td>
<td align="right"><br>2,000<br><br>1,200</td>
</tr>
<tr valign="top">
<td>June 20</td>
<td>Inventory<br>&emsp;&emsp;Accounts&nbsp;Payable<br><ins>[Purchased books on account]</ins></td>
<td></td>
<td align="right">1,600</td>
<td align="right"><br>1,600</td>
</tr>
<tr valign="top">
<td>June 24</td>
<td>Cash<br>Sales&nbsp;Discounts<br>&emsp;&emsp;Accounts&nbsp;Receivable<br><ins>[To record cash received within discount period]</ins></td>
<td></td>
<td align="right">1,960<br>40</td>
<td align="right"><br><br>2,000</td>
</tr>
<tr valign="top">
<td>June 26</td>
<td>Accounts&nbsp;Payable<br>&emsp;&emsp;Cash<br>&emsp;&emsp;Inventory<br><ins>[To record payment within discount period]</ins></td>
<td></td>
<td align="right">1,600</td>
<td align="right"><br>1,584<br>16</td>
</tr>
</tbody>
</table>

## Problem 5: Techno Time Zone (Class Test 02, Section 02)

Full marks 7.5, time 40 minutes. (Tk)

| Date | Transaction |
|:---|:---|
| Mar&nbsp;1 | Bought smart watches on account from Global Electronics, Tk 28,000, FOB shipping point, 1/10, n/30. Freight Tk 400 was paid by the responsible party |
| Mar&nbsp;3 | Sold on account to Digital World, Tk 16,500, 2/15, n/30. Cost Tk 15,400 |
| Mar&nbsp;7 | Received Tk 4,000 credit for watches returned to Global Electronics |
| Mar&nbsp;9 | Paid Global Electronics in full |
| Mar&nbsp;15 | Received full payment from Digital World |
| Mar&nbsp;20 | Bought from Modern Electronics, Tk 19,000, FOB destination, 1/10, n/30. Freight Tk 150 was paid by the responsible party |
| Mar&nbsp;24 | Sold for cash to Prime Retail House, Tk 17,800. Cost Tk 15,100 |
| Mar&nbsp;30 | Refunded Tk 800 to Prime Retail House for defective watches. Cost Tk 680 |

**Required:** Journalize the transactions using a perpetual inventory system.

### Answer

<p align="center"><b>Techno Time Zone</b><br>Journal<br>(Perpetual Inventory System)</p>

<table align="center">
<thead><tr><th>Date</th><th>Account Titles and Explanation</th><th>Ref</th><th>Debit</th><th>Credit</th></tr></thead>
<tbody>
<tr valign="top">
<td>March 1</td>
<td>(i)&nbsp;Inventory<br>&emsp;&emsp;Accounts&nbsp;Payable<br>(ii)&nbsp;Inventory<br>&emsp;&emsp;Cash<br><ins>[Purchased smart watches on account]</ins></td>
<td></td>
<td align="right">28,000<br><br>400</td>
<td align="right"><br>28,000<br><br>400</td>
</tr>
<tr valign="top">
<td>March 3</td>
<td>(i)&nbsp;Accounts&nbsp;Receivable<br>&emsp;&emsp;Sales&nbsp;Revenue<br>(ii)&nbsp;Cost&nbsp;of&nbsp;Goods&nbsp;Sold<br>&emsp;&emsp;Inventory<br><ins>[Sold smart watches on account]</ins></td>
<td></td>
<td align="right">16,500<br><br>15,400</td>
<td align="right"><br>16,500<br><br>15,400</td>
</tr>
<tr valign="top">
<td>March 7</td>
<td>Accounts&nbsp;Payable<br>&emsp;&emsp;Inventory<br><ins>[To record smart watches returned]</ins></td>
<td></td>
<td align="right">4,000</td>
<td align="right"><br>4,000</td>
</tr>
<tr valign="top">
<td>March 9</td>
<td>Accounts&nbsp;Payable<br>&emsp;&emsp;Cash<br>&emsp;&emsp;Inventory<br><ins>[To record payment within discount period]</ins></td>
<td></td>
<td align="right">24,000</td>
<td align="right"><br>23,760<br>240</td>
</tr>
<tr valign="top">
<td>March 15</td>
<td>Cash<br>Sales&nbsp;Discounts<br>&emsp;&emsp;Accounts&nbsp;Receivable<br><ins>[To record cash received within discount period]</ins></td>
<td></td>
<td align="right">16,170<br>330</td>
<td align="right"><br><br>16,500</td>
</tr>
<tr valign="top">
<td>March 20</td>
<td>Inventory<br>&emsp;&emsp;Accounts&nbsp;Payable<br><ins>[Purchased smart watches on account]</ins></td>
<td></td>
<td align="right">19,000</td>
<td align="right"><br>19,000</td>
</tr>
<tr valign="top">
<td>March 24</td>
<td>(i)&nbsp;Cash<br>&emsp;&emsp;Sales&nbsp;Revenue<br>(ii)&nbsp;Cost&nbsp;of&nbsp;Goods&nbsp;Sold<br>&emsp;&emsp;Inventory<br><ins>[Sold smart watches for cash]</ins></td>
<td></td>
<td align="right">17,800<br><br>15,100</td>
<td align="right"><br>17,800<br><br>15,100</td>
</tr>
<tr valign="top">
<td>March 30</td>
<td>(i)&nbsp;Sales&nbsp;Returns&nbsp;and&nbsp;Allowances<br>&emsp;&emsp;Cash<br>(ii)&nbsp;Inventory<br>&emsp;&emsp;Cost&nbsp;of&nbsp;Goods&nbsp;Sold<br><ins>[To record sales return]</ins></td>
<td></td>
<td align="right">800<br><br>680</td>
<td align="right"><br>800<br><br>680</td>
</tr>
</tbody>
</table>
