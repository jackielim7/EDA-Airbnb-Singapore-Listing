# 🏙️ EDA — Airbnb Singapore Listings

An Exploratory Data Analysis (EDA) project that visualizes and analyzes **Airbnb listings in Singapore** to uncover insights about price distribution, room availability, and neighborhood trends.  
This project was developed as part of my **Assurance of Learning (AOL) assignment** using **R programming** with data visualization libraries such as `plotly`, `ggplot2`, and `leaflet`.

---

## 📊 Project Overview

The main objectives of this project are to:
1. Explore the distribution and characteristics of Airbnb listings across Singapore.  
2. Identify trends in **pricing**, **room availability**, and **regional differences**.  
3. Handle missing data and prepare a clean dataset for visualization.  
4. Present the insights through interactive visualizations and a final poster.

---

## 📁 Repository Contents

| File Name | Description |
|------------|-------------|
| `AOL-Code.Rmd` | R Markdown file containing full R code for data cleaning and visualization |
| `listing.csv` | Airbnb Singapore listings dataset |
| `Poster.png` | Visualization poster summarizing EDA insights |

---

## 📈 Key Analyses

1. **Missing Value Handling**  
   - Identified missing values in `reviews_per_month` and imputed using **median** due to skewed distribution.

2. **Regional Segmentation**  
   - Created separate data frames for:  
     - Central Region  
     - North Region  
     - North-East Region  
     - East Region  
     - West Region  

3. **Visualizations**  
   - **Average Price by Room Type** (per region)  
   - **Average Availability (365 days)** per room type  
   - **Listing Count per Region** (bar chart)  
   - **Geospatial Map** using `scattermapbox` to visualize Airbnb distribution across Singapore  
   - **Donut Chart** to show the proportion of room types  

---

## Author
**Jackie Lim**  
📧 [linkedin.com/in/jackie-lim7/](https://linkedin.com/in/jackie-lim7/)  
🎓 Model Deployment Course — BINUS University  
