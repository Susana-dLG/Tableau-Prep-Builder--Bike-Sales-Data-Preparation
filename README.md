# Tableau-Prep-Builder--Bike-Sales-Data-Preparation

> A hands-on project showcasing data cleaning, transformation, and preparation in **Tableau Prep Builder**, using a raw bike sales dataset.
> The cleaned dataset is then used in Tableau Desktop for dashboards and KPI analysis.

![Tableau](https://img.shields.io/badge/Tool-Tableau%20Prep-blue)
![Data Cleaning](https://img.shields.io/badge/Focus-Data%20Cleaning-green)
![Dataset](https://img.shields.io/badge/Dataset-CSV-orange)
![Skills](https://img.shields.io/badge/Skills-ETL%2C%20Data%20Prep%2C%20KPI%20Design-purple)

---

## 📌 Project Overview

This project demonstrates how to use **Tableau Prep Builder** to clean and prepare a raw dataset for analysis. The exercise involves transforming a bike sales CSV file into a clean, structured dataset ready for visualisation in Tableau.

## 🛠 Tools Used

* **Tableau Prep Builder** – for data cleaning and transformation
* **Tableau Desktop** – for dashboard creation and KPI tracking
* **CSV File** – raw input and cleaned output datasets

## 🎯 Skills Demonstrated

* Data cleaning and wrangling
* Splitting and transforming fields
* Date manipulation
* Removing test/unwanted records
* Preparing data for dashboards and KPIs

## 📂 Dataset

* **Source File**: *PD 2021 Wk 1 Input – Bike Sales.csv*
* **Content**: Sales transactions including store, bike type, order date, and customer information

## 🧹 Data Cleaning Process (in Tableau Prep Builder)

1. **Connect and load** the CSV file

   <img width="3070" height="1816" alt="Screenshot 2025-08-18 222009" src="https://github.com/user-attachments/assets/7e9c3905-0ac1-46fa-9c68-1da8a773e356" />

   
3. **Split** the *Store-Bike* field into separate fields: *Store* and *Bike*

   <img width="3060" height="1784" alt="Screenshot 2025-08-18 222846" src="https://github.com/user-attachments/assets/5b2e1199-c996-47f0-bde9-01cd275eeac3" />

   
5. **Clean up** the *Bike* field to retain only three values: *Mountain, Gravel, Road*

   <img width="3052" height="1764" alt="Screenshot 2025-08-18 223118" src="https://github.com/user-attachments/assets/e15e2a48-4cff-45ec-b1b9-7e3a16c09be0" />

   
7. **Create new date fields**:
   * *Quarter*
   * *Day of Month*

   <img width="3064" height="1786" alt="Screenshot 2025-08-18 223330" src="https://github.com/user-attachments/assets/890a9695-3b5c-49a3-b268-4d821ee9ae03" />

     
8. **Remove the first 10 Order IDs**, as they are test values

   <img width="3054" height="1826" alt="Screenshot 2025-08-18 223828" src="https://github.com/user-attachments/assets/c11e3b83-acbf-4997-8e6a-6ff3911a169c" />

   <img width="3062" height="1762" alt="Screenshot 2025-08-18 223640" src="https://github.com/user-attachments/assets/81fb7134-bbbc-45ff-b7fe-078652a78c02" />

   
10. **Output** the cleaned dataset as a CSV file

    <img width="3056" height="1796" alt="Screenshot 2025-08-18 224028" src="https://github.com/user-attachments/assets/3e039cb9-bc9f-4689-bdea-d35ff0dc1e77" />
    <img width="3056" height="1756" alt="Screenshot 2025-08-18 224302" src="https://github.com/user-attachments/assets/fff94160-5a24-4285-b4af-8b5a9895b483" />


**Bonus Step:** Output the first 10 orders separately for reference.

   <img width="3054" height="1826" alt="Screenshot 2025-08-18 223828" src="https://github.com/user-attachments/assets/5d88593c-1e20-4448-bbc7-70460a9d638e" />


## 📊 Dashboard Insights

The cleaned dataset enables the creation of dashboards showing:

* Sales performance by store and bike type
* Customer demand across quarters and days
* Trends in bike category preferences

## 📌 KPIs

* Total Sales
* Sales by Bike Type (Mountain, Gravel, Road)
* Sales by Store Location
* Quarterly Sales Trends
* Daily Order Volumes

---

Made by Susana-dLG Aug 2025
