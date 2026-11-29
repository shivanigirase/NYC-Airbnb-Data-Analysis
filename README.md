# NYC Airbnb Data Analysis using Python

## Project Overview

This project explores Airbnb listings in New York City using Python. The main goal is to analyze listing prices, neighbourhood pricing differences, room types, property availability, and customer ratings to identify useful patterns and business insights.

The project uses data cleaning, exploratory data analysis (EDA), statistical summaries, and visualizations to understand the NYC Airbnb market.

## Objectives

- Clean and prepare the Airbnb listings dataset.
- Analyze the distribution of nightly listing prices.
- Identify neighbourhoods with higher median listing prices.
- Compare prices across different room types.
- Explore listing availability throughout the year.
- Analyze customer ratings and review patterns.
- Generate business findings and recommendations.

## Tools and Technologies

- **Python:** Main programming language
- **Pandas:** Data cleaning and analysis
- **NumPy:** Numerical operations
- **Matplotlib:** Data visualization
- **Seaborn:** Statistical visualizations
- **Jupyter Notebook:** Analysis environment
- **Visual Studio Code:** Development environment

## Dataset

**Source:** [Inside Airbnb](https://insideairbnb.com/get-the-data/)

The project uses the detailed New York City Airbnb listings dataset.

The original dataset contains approximately 29,918 rows and 90 columns. After removing 13 completely empty columns, the dataset contains 29,918 rows and 77 columns.

The analysis focuses on important fields such as:

- Price
- Room type
- Neighbourhood
- Number of reviews
- Review scores
- Availability
- Accommodates
- Bedrooms and beds

## Project Structure

```text
NYC-Airbnb-Data-Analysis/
│
├── data/
│   ├── raw/
│   │   └── listings.csv
│   └── cleaned/
│
├── notebooks/
│   └── Airbnb_Analysis.ipynb
│
├── visualizations/
│   ├── price_distribution.png
│   ├── top_neighbourhoods.png
│   ├── room_type_analysis.png
│   └── availability_distribution.png
│
├── documentation/
│
└── README.md
```

## Data Cleaning and Preparation

The following cleaning steps were performed:

- Removed completely empty columns.
- Checked missing values in important columns.
- Converted price values from text to numeric format.
- Identified duplicate records.
- Analyzed potential price outliers using the IQR method.
- Retained missing price values instead of replacing them with estimated values.

## Exploratory Data Analysis

The project covers the following analyses:

1. **Price Distribution:** Examined the distribution of Airbnb nightly prices and identified the effect of extremely high-priced listings.
2. **Neighbourhood Analysis:** Compared median and average listing prices across neighbourhoods.
3. **Room Type Analysis:** Compared listing counts and median prices for different room types.
4. **Availability Analysis:** Explored how many days listings are available throughout the year.
5. **Review and Rating Analysis:** Examined customer ratings and review counts.

## Visualizations

### 1. Price Distribution

![Price Distribution](visualizations/price_distribution.png)

### 2. Top Neighbourhoods by Median Price

![Top Neighbourhoods](visualizations/top_neighbourhoods.png)

### 3. Room Type Analysis

![Room Type Analysis](visualizations/room_type_analysis.png)

### 4. Availability Distribution

![Availability Distribution](visualizations/availability_distribution.png)

## Key Findings

- NYC Airbnb listing prices are highly right-skewed, with most listings concentrated in lower price ranges.
- Tribeca has the highest median nightly price among the 10 most expensive neighbourhoods, at approximately **$616.50**.
- Entire home/apartment listings are the most common room type among listings with valid prices.
- Hotel rooms have the highest median nightly price, at approximately **$649.94**.
- Shared rooms have the lowest median nightly price, at approximately **$91.12**.
- The median listing availability is **227 days per year**.
- The average customer rating is approximately **4.73 out of 5** among listings with valid ratings.

## Business Recommendations

- Hosts can compare their prices with similar listings in their neighbourhood before setting nightly rates.
- Hosts offering entire homes and apartments should monitor local competition and pricing.
- Private and shared room hosts can focus on affordability and value.
- Hosts should regularly monitor their listing availability.
- Maintaining good customer ratings and guest experiences can help improve listing appeal.

## Conclusion

This project demonstrates how Python can be used for data cleaning, exploratory data analysis, statistical analysis, and visualization.

By analyzing NYC Airbnb listings, the project identifies useful patterns in pricing, neighbourhoods, room types, availability, and customer ratings. These insights can help understand the NYC short-term rental market.

## How to Run the Project

1. Clone or download this repository.
2. Open the project folder in Visual Studio Code.
3. Create and activate a Python virtual environment.
4. Install the required libraries.
5. Open the Jupyter Notebook and run the cells.

Install the libraries using:

pip install pandas numpy matplotlib seaborn jupyter

Open the notebook:

jupyter notebook


Then open `notebooks/Airbnb_Analysis.ipynb`.

---

**Project Type:** Exploratory Data Analysis (EDA)  
**Domain:** Data Analytics  
**Language:** Python