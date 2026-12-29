# Chapter 05: Inventory Recording System

[Back to main page](../README.md)

Inventory = goods a shop keeps for sale (দোকানে বিক্রির জন্য রাখা মাল)

```mermaid
flowchart TD
    A["Inventory Recording System"] --> B["Perpetual (final)"]
    A --> C["Periodic (covered in mid)"]
```

## Perpetual Inventory System

- Stock is updated instantly
- After every purchase and sale
- Real-time update (সাথে সাথে হিসাব)

## Periodic Inventory System

- Stock is counted later (for example, monthly or yearly)
- At the end of the period
- Not after every purchase and sale

## Perpetual vs Periodic ***

| Perpetual | Periodic |
|---|---|
| Recording after every sale | Recording at period end |
| Stock info known at any time | Stock info known after counting |
| Cost = High | Cost = Low |
| Suitable for large business | Suitable for small business |
| Ex: Supermarket (Prince Bazar) | Ex: Small grocery shops |

## FOB = Free on Board **

It decides who pays the delivery charge and when ownership of the goods passes from seller to buyer.

| | FOB Shipping Point | FOB Destination |
|---|---|---|
| Who pays delivery cost | Buyer | Seller |
| Goods become the buyer's | When they leave the seller's shop | When they reach the buyer |

- **Shipping point:** দোকান থেকে বের হলেই মাল ক্রেতার, তাই ভাড়া ক্রেতা দিবে
- **Destination:** বাসায় পৌঁছানোর পর মাল ক্রেতার, তাই ভাড়া বিক্রেতার

## Credit Term

**2/10, n/30**

| Part | Meaning |
|---|---|
| 2 | Discount rate = 2% |
| 10 | Discount period (days) |
| n | Net |
| 30 | Days (deadline) |

যে item থাকুক না কেন সেটা **Inventory** (asset: বাড়লে Dr, কমলে Cr)

Note: মনে রাখতে হবে কার কথা বলা হয়েছে।

## Problem 1: Kern's Book Warehouse

Credit terms to all customers: 2/10, n/30. Inventory at the end of May: $1,800.

| Date | Transaction |
|---|---|
| June 1 | Bought books on account from Binsfeld, $1,600, FOB destination, 2/10, n/30. Freight $50 was paid by the right party |
| 3 | Sold books on account to Reading Rainbow, $2,500. Cost $1,440 |
| 6 | Got $100 credit for books returned to Binsfeld |
| 9 | Paid Binsfeld in full, less discount |
| 15 | Received full payment from Reading Rainbow |
| 17 | Sold books on account to Rapp Books, $1,800. Cost $1,080 |
| 20 | Bought books on account from McGinn, $1,800, FOB destination, 2/15, n/30. Freight $60 was paid by the right party |
| 24 | Received full payment from Rapp Books |
| 26 | Paid McGinn in full, less discount |
| 28 | Sold books on account to Baeten, $1,600. Cost $970 |
| 30 | Gave Baeten $120 credit for returned books. Cost $72 |

**Required:** Journalize the transactions using a perpetual inventory system.

### Answer

<p align="center"><b>Kern's Book Warehouse</b><br>Journal<br>(Perpetual Inventory System)</p>

| Date | Accounts titles and explanation | Ref | Debit | Credit |
|---|---|---|---:|---:|
| June 1 | Inventory | | 1,600 | |
| | &emsp;Accounts Payable | | | 1,600 |
| | <ins>[purchased books on account]</ins> | | | |
| | &nbsp; | | | |
| June 3 | (i) Accounts Receivable | | 2,500 | |
| | &emsp;Sales Revenue | | | 2,500 |
| | (ii) Cost of goods sold | | 1,440 | |
| | &emsp;Inventory | | | 1,440 |
| | <ins>[sold books on account]</ins> | | | |
| | &nbsp; | | | |
| June 6 | Accounts Payable | | 100 | |
| | &emsp;Inventory | | | 100 |
| | <ins>[To record books returned]</ins> | | | |
| | &nbsp; | | | |
| June 9 | Accounts Payable | | 1,500 | |
| | &emsp;Cash | | | 1,470 |
| | &emsp;Inventory | | | 30 |
| | <ins>[To record payment within discount]</ins> | | | |
| | &nbsp; | | | |
| June 15 | Cash | | 2,500 | |
| | &emsp;Accounts Receivable | | | 2,500 |
| | <ins>[To record cash received]</ins> | | | |
| | &nbsp; | | | |
| June 17 | (i) Accounts Receivable | | 1,800 | |
| | &emsp;Sales Revenue | | | 1,800 |
| | (ii) Cost of goods sold | | 1,080 | |
| | &emsp;Inventory | | | 1,080 |
| | <ins>[sold books on account]</ins> | | | |
| | &nbsp; | | | |
| June 20 | Inventory | | 1,800 | |
| | &emsp;Accounts Payable | | | 1,800 |
| | <ins>[purchased books on account]</ins> | | | |
| | &nbsp; | | | |
| June 24 | Cash | | 1,764 | |
| | Sales discounts | | 36 | |
| | &emsp;Accounts Receivable | | | 1,800 |
| | <ins>[To record cash received within discount]</ins> | | | |
| | &nbsp; | | | |
| June 26 | Accounts Payable | | 1,800 | |
| | &emsp;Cash | | | 1,764 |
| | &emsp;Inventory | | | 36 |
| | <ins>[To record payment within discount]</ins> | | | |
| | &nbsp; | | | |
| June 28 | (i) Accounts Receivable | | 1,600 | |
| | &emsp;Sales Revenue | | | 1,600 |
| | (ii) Cost of goods sold | | 970 | |
| | &emsp;Inventory | | | 970 |
| | <ins>[sold books on account]</ins> | | | |
| | &nbsp; | | | |
| June 30 | (i) Sales returns & allowances | | 120 | |
| | &emsp;Accounts Receivable | | | 120 |
| | (ii) Inventory | | 72 | |
| | &emsp;Cost of goods sold | | | 72 |
| | <ins>[To record sales return]</ins> | | | |

## Problem 2: Renner Hardware Store

Opening balances: Cash $5,000, Owner's Capital $5,000.

| Date | Transaction |
|---|---|
| May 1 | Bought merchandise on account from Braun's, $4,200, 2/10, n/30 |
| 2 | Sold merchandise on account $2,100, 1/10, n/30. Cost $1,300 |
| 5 | Got $300 credit from Braun's for returned merchandise |
| 9 | Received full payment, less discount, for the May 2 sale |
| 10 | Paid Braun's in full, less discount |
| 11 | Bought supplies for cash $400 |
| 12 | Bought merchandise for cash $1,400 |
| 15 | Got a $150 refund for poor quality merchandise bought for cash |
| 17 | Bought merchandise from Valley, $1,300, FOB shipping point, 2/10, n/30 |
| 19 | Paid $130 freight on the May 17 purchase |
| 24 | Sold merchandise for cash $3,200. Cost $2,000 |
| 25 | Bought merchandise from Lumley, $620, FOB destination, 2/10, n/30 |
| 27 | Paid Valley in full, less discount |
| 29 | Refunded $70 to cash customers for defective merchandise. Its value was $30 |
| 31 | Sold merchandise on account $1,000, n/30. Cost $560 |

**Required:** Journalize the transactions using a perpetual inventory system, and prepare an income statement up to gross profit.

### Answer

<p align="center"><b>Renner Hardware Store</b><br>Journal<br>(Perpetual Inventory System)</p>

| Date | Accounts titles and explanation | Ref | Debit | Credit |
|---|---|---|---:|---:|
| May 1 | Inventory | | 4,200 | |
| | &emsp;Accounts Payable | | | 4,200 |
| | <ins>[purchased merchandise on account]</ins> | | | |
| | &nbsp; | | | |
| May 2 | (i) Accounts Receivable | | 2,100 | |
| | &emsp;Sales Revenue | | | 2,100 |
| | (ii) Cost of goods sold | | 1,300 | |
| | &emsp;Inventory | | | 1,300 |
| | <ins>[sold merchandise on account]</ins> | | | |
| | &nbsp; | | | |
| May 5 | Accounts Payable | | 300 | |
| | &emsp;Inventory | | | 300 |
| | <ins>[To record merchandise return]</ins> | | | |
| | &nbsp; | | | |
| May 9 | Cash | | 2,079 | |
| | Sales discounts | | 21 | |
| | &emsp;Accounts Receivable | | | 2,100 |
| | <ins>[To record cash received within discount]</ins> | | | |
| | &nbsp; | | | |
| May 10 | Accounts Payable | | 3,900 | |
| | &emsp;Cash | | | 3,822 |
| | &emsp;Inventory | | | 78 |
| | <ins>[To record payment within discount]</ins> | | | |
| | &nbsp; | | | |
| May 11 | Supplies | | 400 | |
| | &emsp;Cash | | | 400 |
| | <ins>[purchased supplies for cash]</ins> | | | |
| | &nbsp; | | | |
| May 12 | Inventory | | 1,400 | |
| | &emsp;Cash | | | 1,400 |
| | <ins>[purchased merchandise for cash]</ins> | | | |
| | &nbsp; | | | |
| May 15 | Cash | | 150 | |
| | &emsp;Inventory | | | 150 |
| | <ins>[To record refund for poor quality merchandise]</ins> | | | |
| | &nbsp; | | | |
| May 17 | Inventory | | 1,300 | |
| | &emsp;Accounts Payable | | | 1,300 |
| | <ins>[purchased merchandise on account]</ins> | | | |
| | &nbsp; | | | |
| May 19 | Inventory | | 130 | |
| | &emsp;Cash | | | 130 |
| | <ins>[To record paid freight]</ins> | | | |
| | &nbsp; | | | |
| May 24 | (i) Cash | | 3,200 | |
| | &emsp;Sales Revenue | | | 3,200 |
| | (ii) Cost of goods sold | | 2,000 | |
| | &emsp;Inventory | | | 2,000 |
| | <ins>[To record cost of merchandise sold]</ins> | | | |
| | &nbsp; | | | |
| May 25 | Inventory | | 620 | |
| | &emsp;Accounts Payable | | | 620 |
| | <ins>[purchased merchandise on account]</ins> | | | |
| | &nbsp; | | | |
| May 27 | Accounts Payable | | 1,300 | |
| | &emsp;Cash | | | 1,274 |
| | &emsp;Inventory | | | 26 |
| | <ins>[To record payment within discount]</ins> | | | |
| | &nbsp; | | | |
| May 29 | (i) Sales returns & allowances | | 70 | |
| | &emsp;Cash | | | 70 |
| | (ii) Inventory | | 30 | |
| | &emsp;Cost of goods sold | | | 30 |
| | <ins>[To record refund to cash customers]</ins> | | | |
| | &nbsp; | | | |
| May 31 | (i) Accounts Receivable | | 1,000 | |
| | &emsp;Sales Revenue | | | 1,000 |
| | (ii) Cost of goods sold | | 560 | |
| | &emsp;Inventory | | | 560 |
| | <ins>[sold merchandise on account]</ins> | | | |

### Income statement up to gross profit

<p align="center"><b>Renner Hardware Store</b><br>Income Statement (Partial)<br>For the month ended May 31, 2017</p>

| Particulars | Tk | Tk |
|---|---:|---:|
| Sales Revenue | 6,300 | |
| Less: Sales returns and allowances | (70) | |
| Less: Sales discounts | (21) | |
| &emsp;&emsp;Net Sales | | 6,209 |
| Less: Cost of goods sold | | (3,830) |
| &emsp;&emsp;Gross profit | | <ins>2,379</ins> |

## Problem 3: Yolanda's Discorama

Opening balances: Cash $1,800, Inventory $2,500, Owner's Capital $4,300.

| Date | Transaction |
|---|---|
| Apr 5 | Bought golf discs, bags and other inventory on account from Mumford, $1,200, FOB shipping point, 2/10, n/60 |
| 7 | Paid $50 freight on the Mumford purchase |
| 9 | Got $100 credit from Mumford for returned merchandise |
| 10 | Sold merchandise on account $900, n/30. Cost $540 |
| 12 | Bought shirts and accessories on account from Saucer, $670, 1/10, n/30 |
| 14 | Paid Mumford in full, less discount |
| 17 | Got $70 credit from Saucer for returned merchandise |
| 20 | Sold on account $610, n/30. Cost $370 |
| 21 | Paid Saucer in full, less discount |
| 27 | Gave customers a $20 allowance for flawed clothing |
| 30 | Received $900 from customers on account |

**Required:** Journalize the transactions using a perpetual inventory system, and prepare a trial balance.

### Answer

<p align="center"><b>Yolanda's Discorama</b><br>Journal<br>(Perpetual Inventory System)</p>

| Date | Accounts titles and explanation | Ref | Debit | Credit |
|---|---|---|---:|---:|
| April 5 | Inventory | | 1,200 | |
| | &emsp;Accounts Payable | | | 1,200 |
| | <ins>[purchased golf discs, bags and other inventory on account]</ins> | | | |
| | &nbsp; | | | |
| April 7 | Inventory | | 50 | |
| | &emsp;Cash | | | 50 |
| | <ins>[paid freight on Mumford]</ins> | | | |
| | &nbsp; | | | |
| April 9 | Accounts Payable | | 100 | |
| | &emsp;Inventory | | | 100 |
| | <ins>[To record merchandise return]</ins> | | | |
| | &nbsp; | | | |
| April 10 | (i) Accounts Receivable | | 900 | |
| | &emsp;Sales Revenue | | | 900 |
| | (ii) Cost of goods sold | | 540 | |
| | &emsp;Inventory | | | 540 |
| | <ins>[sold merchandise on account]</ins> | | | |
| | &nbsp; | | | |
| April 12 | Inventory | | 670 | |
| | &emsp;Accounts Payable | | | 670 |
| | <ins>[purchased disc golf shirts and other accessories on account]</ins> | | | |
| | &nbsp; | | | |
| April 14 | Accounts Payable | | 1,100 | |
| | &emsp;Cash | | | 1,078 |
| | &emsp;Inventory | | | 22 |
| | <ins>[To record payment within discount]</ins> | | | |
| | &nbsp; | | | |
| April 17 | Accounts Payable | | 70 | |
| | &emsp;Inventory | | | 70 |
| | <ins>[To record merchandise returned]</ins> | | | |
| | &nbsp; | | | |
| April 20 | (i) Accounts Receivable | | 610 | |
| | &emsp;Sales Revenue | | | 610 |
| | (ii) Cost of goods sold | | 370 | |
| | &emsp;Inventory | | | 370 |
| | <ins>[made sale on account]</ins> | | | |
| | &nbsp; | | | |
| April 21 | Accounts Payable | | 600 | |
| | &emsp;Cash | | | 594 |
| | &emsp;Inventory | | | 6 |
| | <ins>[To record payment within discount]</ins> | | | |
| | &nbsp; | | | |
| April 27 | Sales returns & allowances | | 20 | |
| | &emsp;Accounts Receivable | | | 20 |
| | <ins>[To record allowance to customers]</ins> | | | |
| | &nbsp; | | | |
| April 30 | Cash | | 900 | |
| | &emsp;Accounts Receivable | | | 900 |
| | <ins>[To record payments from customers]</ins> | | | |

### Trial balance

<p align="center"><b>Yolanda's Discorama</b><br>Trial Balance<br>April 30, 2017</p>

| SL No | Accounts titles | Ref | Debit | Credit |
|---|---|---|---:|---:|
| 1. | Cash | | 978 | |
| 2. | Accounts Receivable | | 590 | |
| 3. | Inventory | | 3,312 | |
| 4. | Owner's Capital | | | 4,300 |
| 5. | Sales Revenue | | | 1,510 |
| 6. | Sales returns & allowances | | 20 | |
| 7. | Cost of goods sold | | 910 | |
| | | | <ins>5,810</ins> | <ins>5,810</ins> |

## Problem 4: Shapla Book Distributors (Class Test 02)

Full marks 7.5, time 30 minutes. Credit terms to all customers: 2/10, n/30. Inventory at the end of May: $2,000.

| Date | Transaction |
|---|---|
| June 1 | Bought books on account from Sopan, $1,800, FOB shipping point, 2/10, n/30. Freight $60 was paid by the right party |
| 3 | Sold books on account to Pathak Library, $2,700, FOB destination. Cost $1,620 |
| 4 | Gave Pathak Library $100 credit for returned books. Cost $60 |
| 6 | Got $150 credit for books returned to Sopan |
| 9 | Paid Sopan in full |
| 12 | Received cash in full from Pathak Library |
| 17 | Sold books on account to Alo Book Corner, $2,000. Cost $1,200 |
| 20 | Bought books on account from Prothoma, $1,600, FOB destination, 1/15, n/30 |
| 24 | Received full payment from Alo Book Corner, less discount |
| 26 | Paid Prothoma in full |

**Required:** Journalize the transactions using a perpetual inventory system.

### Answer

<p align="center"><b>Shapla Book Distributors</b><br>Journal<br>(Perpetual Inventory System)</p>

| Date | Accounts titles and explanation | Ref | Debit | Credit |
|---|---|---|---:|---:|
| June 1 | (i) Inventory | | 1,800 | |
| | &emsp;Accounts Payable | | | 1,800 |
| | (ii) Inventory | | 60 | |
| | &emsp;Cash | | | 60 |
| | <ins>[purchased books on account]</ins> | | | |
| | &nbsp; | | | |
| June 3 | (i) Accounts Receivable | | 2,700 | |
| | &emsp;Sales Revenue | | | 2,700 |
| | (ii) Cost of goods sold | | 1,620 | |
| | &emsp;Inventory | | | 1,620 |
| | <ins>[sold books on account]</ins> | | | |
| | &nbsp; | | | |
| June 4 | (i) Sales returns & allowances | | 100 | |
| | &emsp;Accounts Receivable | | | 100 |
| | (ii) Inventory | | 60 | |
| | &emsp;Cost of goods sold | | | 60 |
| | <ins>[To record sale returned]</ins> | | | |
| | &nbsp; | | | |
| June 6 | Accounts Payable | | 150 | |
| | &emsp;Inventory | | | 150 |
| | <ins>[To record books returned]</ins> | | | |
| | &nbsp; | | | |
| June 9 | Accounts Payable | | 1,650 | |
| | &emsp;Cash | | | 1,617 |
| | &emsp;Inventory | | | 33 |
| | <ins>[To record payment within discount]</ins> | | | |
| | &nbsp; | | | |
| June 12 | Cash | | 2,548 | |
| | Sales discounts | | 52 | |
| | &emsp;Accounts Receivable | | | 2,600 |
| | <ins>[To record cash received within discount]</ins> | | | |
| | &nbsp; | | | |
| June 17 | (i) Accounts Receivable | | 2,000 | |
| | &emsp;Sales Revenue | | | 2,000 |
| | (ii) Cost of goods sold | | 1,200 | |
| | &emsp;Inventory | | | 1,200 |
| | <ins>[sold books on account]</ins> | | | |
| | &nbsp; | | | |
| June 20 | Inventory | | 1,600 | |
| | &emsp;Accounts Payable | | | 1,600 |
| | <ins>[purchased books on account]</ins> | | | |
| | &nbsp; | | | |
| June 24 | Cash | | 1,960 | |
| | Sales discounts | | 40 | |
| | &emsp;Accounts Receivable | | | 2,000 |
| | <ins>[To record cash received within discount]</ins> | | | |
| | &nbsp; | | | |
| June 26 | Accounts Payable | | 1,600 | |
| | &emsp;Cash | | | 1,584 |
| | &emsp;Inventory | | | 16 |
| | <ins>[To record payment within discount]</ins> | | | |

## Problem 5: Techno Time Zone (Class Test 02, Section 02)

Full marks 7.5, time 40 minutes. (Tk)

| Date | Transaction |
|---|---|
| Mar 1 | Bought smart watches on account from Global Electronics, Tk 28,000, FOB shipping point, 1/10, n/30. Freight Tk 400 was paid by the right party |
| 3 | Sold on account to Digital World, Tk 16,500, 2/15, n/30. Cost Tk 15,400 |
| 7 | Got Tk 4,000 credit for watches returned to Global Electronics |
| 9 | Paid Global Electronics in full |
| 15 | Received full payment from Digital World |
| 20 | Bought from Modern Electronics, Tk 19,000, FOB destination, 1/10, n/30. Freight Tk 150 was paid by the right party |
| 24 | Sold for cash to Prime Retail House, Tk 17,800. Cost Tk 15,100 |
| 30 | Refunded Tk 800 to Prime Retail House for defective watches. Cost Tk 680 |

**Required:** Journalize the transactions using a perpetual inventory system.

### Answer

<p align="center"><b>Techno Time Zone</b><br>Journal<br>(Perpetual Inventory System)</p>

| Date | Accounts titles and explanation | Ref | Debit | Credit |
|---|---|---|---:|---:|
| March 1 | (i) Inventory | | 28,000 | |
| | &emsp;Accounts Payable | | | 28,000 |
| | (ii) Inventory | | 400 | |
| | &emsp;Cash | | | 400 |
| | <ins>[purchased smart watches on account]</ins> | | | |
| | &nbsp; | | | |
| March 3 | (i) Accounts Receivable | | 16,500 | |
| | &emsp;Sales Revenue | | | 16,500 |
| | (ii) Cost of goods sold | | 15,400 | |
| | &emsp;Inventory | | | 15,400 |
| | <ins>[sold smart watches on account]</ins> | | | |
| | &nbsp; | | | |
| March 7 | Accounts Payable | | 4,000 | |
| | &emsp;Inventory | | | 4,000 |
| | <ins>[To record smart watches returned]</ins> | | | |
| | &nbsp; | | | |
| March 9 | Accounts Payable | | 24,000 | |
| | &emsp;Cash | | | 23,760 |
| | &emsp;Inventory | | | 240 |
| | <ins>[To record payment within discount]</ins> | | | |
| | &nbsp; | | | |
| March 15 | Cash | | 16,170 | |
| | Sales discounts | | 330 | |
| | &emsp;Accounts Receivable | | | 16,500 |
| | <ins>[To record cash received within discount]</ins> | | | |
| | &nbsp; | | | |
| March 20 | Inventory | | 19,000 | |
| | &emsp;Accounts Payable | | | 19,000 |
| | <ins>[purchased smart watches on account]</ins> | | | |
| | &nbsp; | | | |
| March 24 | (i) Cash | | 17,800 | |
| | &emsp;Sales Revenue | | | 17,800 |
| | (ii) Cost of goods sold | | 15,100 | |
| | &emsp;Inventory | | | 15,100 |
| | <ins>[sold smart watches for cash]</ins> | | | |
| | &nbsp; | | | |
| March 30 | (i) Sales returns & allowances | | 800 | |
| | &emsp;Cash | | | 800 |
| | (ii) Inventory | | 680 | |
| | &emsp;Cost of goods sold | | | 680 |
| | <ins>[To record sale returns]</ins> | | | |
