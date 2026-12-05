# 💻 Laptop Market Analysis – Flipkart

## 📌 Project Overview

This project focuses on collecting laptop product information from Flipkart through **Web Scraping** and performing **Exploratory Data Analysis (EDA)** to understand laptop market trends.

The scraped data was cleaned, processed, and analysed to explore brand popularity, pricing patterns, laptop configurations, discounts, and customer ratings.

The main goal is to transform raw e-commerce data into meaningful insights using Python.

## 🎯 Project Objectives

- Scrape laptop product listings from Flipkart.
- Collect product details such as laptop name, brand, price, MRP, discount, and rating.
- Clean and preprocess the scraped data.
- Extract important specifications such as processor, RAM, SSD, and display size.
- Perform Exploratory Data Analysis (EDA).
- Identify popular brands and common laptop configurations.
- Analyse relationships between laptop prices and specifications.
- Generate meaningful business insights through visualizations.

## 🔄 Project Workflow

1. **Web Scraping:** Collected laptop product information from Flipkart.
2. **Data Collection:** Stored the scraped product details in a structured dataset.
3. **Data Cleaning:** Handled missing values, duplicates, and inconsistent data.
4. **Feature Extraction:** Extracted brand, processor, RAM, SSD, and display information.
5. **Exploratory Data Analysis:** Analysed distributions, patterns, and relationships.
6. **Data Visualization:** Created charts to understand the findings.
7. **Business Insights:** Identified important trends in the laptop market.

## 📊 Dataset Overview

| Description | Details |
|---|---|
| Data Source | Flipkart |
| Data Collection Method | Web Scraping |
| Original Records | 984 |
| Records After Cleaning | 566 |
| Data Type | Laptop Product Listings |

### Key Features

- Laptop_Name
- Brand
- Price
- MRP
- Discount
- Rating
- Processor
- RAM
- SSD
- Display

## 🛠️ Technologies & Libraries Used

- **Python** – Programming language
- **Pandas** – Data cleaning and manipulation
- **Regex** – Extracting laptop specifications from text
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical data visualization
- **Jupyter Notebook** – Development environment

## 📈 Exploratory Data Analysis

The following analyses and visualizations were performed:

1. Top 10 Laptop Brands
2. Laptop Price Distribution
3. RAM Distribution
4. SSD Distribution
5. RAM vs Laptop Price
6. Average Price by Brand
7. Price vs Customer Rating
8. Correlation Heatmap

## 🔍 Key Findings & Business Insights

- HP (26%) and ASUS (22%) have the highest number of laptop listings.
- 16 GB and 8 GB are the most common RAM configurations.
- 512 GB SSD is the most frequently listed storage capacity.
- RAM (0.76) and SSD (0.72) show strong positive correlations with laptop prices.
- Apple, Microsoft, and Samsung have the highest average laptop prices.
- The average discount is approximately 18.77%.
- Most laptops are priced between ₹40,000 and ₹1,00,000.
- Higher laptop prices do not necessarily guarantee better customer ratings.

## 📝 Conclusion

This project combines Web Scraping and Exploratory Data Analysis to understand the Flipkart laptop market.

Starting with 984 scraped laptop listings, the dataset was cleaned and reduced to 566 records for analysis.

The findings indicate that RAM and SSD capacity have stronger relationships with laptop prices than display size or discounts.

This project provided an opportunity to understand the complete data analytics workflow, from collecting raw data to extracting meaningful business insights.

## ⚠️ Limitations

- The dataset represents a snapshot of Flipkart listings.
- Actual product sales information was not available.
- Some products had missing customer ratings.
- Correlation does not imply causation.

