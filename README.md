# 📊 Ethereum Gas Price Analysis by Hour of Day (Dune Analytics)

## 📌 Project Overview
This project provides an on-chain data analysis tracking the fluctuations of Ethereum gas prices over a 24-hour cycle. By analyzing block transactions from the past 30 days, this study identifies the most cost-effective hours to execute smart contracts and transactions, helping decentralized applications (dApps) optimize operational costs.

## 🔍 Key Insights
* **Peak Hours:** Network congestion and gas prices surge significantly between **13:00 and 16:00 UTC**, making it the most expensive time for transactions.
* **Optimal Windows:** The most economical hours to interact with the network are early in the morning, specifically between **05:00 and 07:00 UTC**, where gas costs drop by over 50% compared to peak hours.

## 🛠️ Tech Stack & Methodology
* **Database & Engine:** Dune SQL (Trino/Spark SQL syntax) querying live `ethereum.transactions` data.
* **Data Transformation:** Extracted precise hour metrics using `EXTRACT(HOUR FROM block_time)` and calculated dynamic historical averages.
* **Visualization:** Bar charts mapped to density metrics for clear executive reporting.

## 📈 Dashboard Visualization
Here is the analytical distribution of the average gas price (Gwei) relative to the time of day:

![Ethereum Gas Price Trends by Time of Day](ethereum_gas_chart.png)

## 💻 SQL Query Utilized
```sql
SELECT 
    EXTRACT(HOUR FROM block_time) AS hour_of_day,
    AVG(gas_price / 1e9) AS avg_gas_price_gwei,
    COUNT(*) AS total_transactions
FROM 
    ethereum.transactions
WHERE 
    block_time >= CURRENT_DATE - INTERVAL '30' DAY
GROUP BY 
    1
ORDER BY 
    hour_of_day ASC;
