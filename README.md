# UPI Transactions Analysis - Power BI

## 📊 Tools Used
- Power BI Desktop — data modeling & visualization
- DAX — calculated columns

## 📁 Dataset
UPI Transactions 2024 with columns:
City, Currency, Amount, Remaining Balance,
BankNameSent, BankNameReceived, Gender,
CustomerAge, MerchantName, PaymentMode,
Purpose, TransactionType, DeviceType

## 🔧 DAX Calculated Column
**Age Group:**
```dax
Age Group = 
IF('UPI Transactions'[CustomerAge]<=25,"A1",
IF('UPI Transactions'[CustomerAge]<=35,"A2","A3"))
```
- A1 = 25 and under
- A2 = 26 to 35
- A3 = 36 and above

## 📊 Dashboard Pages

**Page 1 — Transactions By Month**
- Monthly transaction amounts for Year 2024
- Toggle between Line/Column chart for Amounts & Balance
- 10 interactive slicers (Gender, City, Bank, Age Group etc.)

**Page 2 — Matrix Analysis**
- City vs Month breakdown
- Amount and Remaining Balance by Currency
- Conditional formatting on high values

## 📸 Dashboard Screenshots

### Line Chart - Amounts
![Line Amounts](https://github.com/namratac05/upi-transactions-analysis/blob/main/Page%201%20-line%20chart%20amounts.png?raw=true
)

### Column Chart - Amounts
![Column Amounts](https://github.com/namratac05/upi-transactions-analysis/blob/main/Page%201%20-%20column%20chart%20amounts.png?raw=true)

### Line Chart - Balance
![Line Balance](https://github.com/namratac05/upi-transactions-analysis/blob/main/Page%201%20-%20line%20chart%20balance.png?raw=true
)

### Column Chart - Balance
![Column Balance](https://github.com/namratac05/upi-transactions-analysis/blob/main/Page%201%20-%20column%20chart%20balance.png?raw=true)

### Matrix View
![Matrix](https://github.com/namratac05/upi-transactions-analysis/blob/main/Page%202%20-%20Matrix.png?raw=true)
