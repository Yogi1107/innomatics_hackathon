# Food Delivery Data Integration & Analysis

## 📌 Project Overview

This project simulates a real-world data engineering scenario where transactional data, user master data, and restaurant metadata are stored in siloed systems and different file formats. The objective is to integrate these datasets into a "Single Source of Truth" to perform business intelligence and behavioral analysis.

## 📂 Source Files

The analysis is built upon three primary data sources:

1. **`orders.csv` (Transactional):** Contains individual order details, timestamps, and transaction amounts.
2. **`users.json` (User Master):** Contains user demographics, location (City), and loyalty status (Membership).
3. **`restaurants.sql` (Restaurant Master):** Contains the catalog of restaurants, including cuisine types and customer ratings.

## ⚙️ Data Integration Workflow

To combine these files, a **Left Join** strategy was employed to ensure no transactional data (orders) was lost during the enrichment process.

### The Merging Process:

* **Step 1:** Load the CSV and JSON files into Pandas DataFrames.
* **Step 2:** Parse the SQL script using a temporary SQLite connection to extract the `restaurants` table.
* **Step 3:** Join `orders` with `users` on the **`user_id`** key.
* **Step 4:** Join the resulting dataset with `restaurants` on the **`restaurant_id`** key.

## 📊 Key Insights & Analytics

After generating the `final_food_delivery_dataset.csv`, the following metrics were calculated:

### 1. Revenue & Geography

* **Hyderabad Performance:** Generated a total revenue of **₹1,889,367**.
* **Top Gold City:** **Chennai** emerged as the highest revenue-generating city specifically for Gold members, totaling 1,337 orders.

### 2. User Behavior

* **Membership Split:** Exactly **50%** (4,987) of orders were placed by Gold members.
* **High-Value Users:** **2,544** distinct users have spent more than ₹1,000 in total.
* **Average Order Value (AOV):** Gold members spend an average of **₹797.15** per order.

### 3. Cuisine & Restaurant Performance

* **Top Cuisine:** **Mexican** cuisine holds the highest average order value across the platform.
* **Quality Impact:** Restaurants with a rating of **4.6 – 5.0** generated the most revenue, indicating that higher-rated restaurants drive higher transaction volumes/values.
* **High-AOV Restaurants:** **Ruchi Mess Multicuisine** was identified as a high-performing restaurant with a high AOV despite having a lower order frequency (< 20 orders).

### 4. Seasonality

* **Peak Period:** The highest total revenue was recorded in **Q3 (July–September)**.

## 🛠️ Technology Stack

* **Language:** Python 3.x
* **Libraries:** Pandas (Data manipulation), SQLite3 (SQL parsing), JSON (Data extraction).
* **Environment:** Jupyter Notebook / Python Script.

## 🚀 How to Use the Output

The final merged file `final_food_delivery_dataset.csv` should be used as the primary source for any further visualization in tools like Tableau, PowerBI, or Matplotlib to explore deeper trends in user retention and cuisine popularity.