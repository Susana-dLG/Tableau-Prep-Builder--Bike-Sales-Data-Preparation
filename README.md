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
   
3. **Split** the *Store-Bike* field into separate fields: *Store* and *Bike*
   
5. **Clean up** the *Bike* field to retain only three values: *Mountain, Gravel, Road*
   
7. **Create new date fields**:
   * *Quarter*
   * *Day of Month*

     
8. **Remove the first 10 Order IDs**, as they are test values

   
10. **Output** the cleaned dataset as a CSV file

    

**Bonus Step:** Output the first 10 orders separately for reference.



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

Made by Susana-dLG 
