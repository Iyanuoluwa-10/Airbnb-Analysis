# Airbnb-Analysis
## Project Title: Airbnb Market Intelligence, Listing Pricing and Guest Experience Analytics 

### Project Overview: 
This project focuses on analyzing Airbnb listing data across ten cities to understand market distribution, advertized prices, property characteristics, host performance and guest review activity.
The aim is to provide useful insights into how Airbnb listings differ across locations and property types, how hosts perform, and how guest reviews relate to listing ratings. 
This project uses SQL Server for data preparation, data validation and analysis, and Power BI to develop interactive dashboards for presenting the findings.

### Business Problem 
The accommodation marketplace contains listings with different prices, property types, room arrangements, host characteristics and guest ratings across locations. Understanding these differences can help hosts, prospective hosts, guests and other marketplace stakeholders make more informed decisions.
This project investigates these differences across 10 cities to provide insights into listing distribution, pricing patterns, host performance and review activity.

### Project Questions and Objectives
The project aims to answer the following business questions:
-  Which cities have the highest and lowest numbers of Airbnb listings?
-  How do advertised listing prices vary across the 10 cities?
-  Which room types and property types are most common?
-  What listing characteristics are associated with higher advertised prices?
-  How do host characteristics and performance indicators vary across cities?
-  Which listings receive the highest review activity?
-  How do listing-level review scores differ across property types and locations?
-  Are there observable relationships between review activity and listing-level review ratings?
-  Can listing prices be estimated using property characteristics and other available listing 
information?

The project objectives are to:
- Understand Airbnb listing distribution across the selected cities.
- Investigate advertised pricing patterns.
- Compare property types and room types.
- Examine host characteristics and available performance indicators.
- Analyze historical review activity.
- Investigate listing-level review ratings.
- Develop an appropriate price prediction model.

### Dataset Description
The project uses two datasets:
- Listings Table which contains information about Airbnb listings, hosts, locations, property types, room types, advertised prices, accommodation capacity and review scores.
- Reviews Table which contains guest review information, including listing IDs, review IDs, review dates and reviewer IDs.

### Tools Used
- Microsoft SQL Server for Data preparation, validation, querying and analysis
- Microsoft Power BI for DAX calculations, data visualization and dashboard development
- GitHub for documentation and portfolio building

### Data Cleaning and Preparation
In the initial phase of Data Cleaning and Preparation, the data was loaded into Microsoft SQL server and the following actions were performed
- Examined the Listings and Reviews datasets to understand their structure and contents
- Checked for missing values, duplicate records, invalid values, and data consistency issues
- Investigated missing values in important columns, including bedrooms, listing names, and review scores
- Identified duplicate review records
- Checked the validity of listing attributes, including accommodation capacity and prices
- Prepared the datasets for analysis

### Exploratory Data Analysis
- Examined listing distribution across the 10 cities.
- Explored room types and property types.
- Investigated advertised prices across cities and listing characteristics.
- Examined host characteristics and performance indicators.
- Analyzed review activity, review distribution, and listing scores.

### Data Analysis
SQL queries used for analysis were:

Listing Distribution by City
```
SELECT city,
COUNT(*) AS Total_Listings
FROM dbo.Listings
GROUP BY city
ORDER BY Total_Listings DESC
```
Listing Distribution by Room Type
```
SELECT room_type,
COUNT(*) AS Total_Listings
FROM dbo.Listings
WHERE room_type IS NOT NULL
GROUP BY room_type
ORDER BY Total_Listings DESC;
```
Listing Distribution by Property Type
```
SELECT property_type,
COUNT(*) AS Total_Listings
FROM dbo.Listings
GROUP BY property_type
ORDER BY Total_Listings DESC;
```
Average, Minimum and Maximum Prices by City
```
SELECT city,
AVG(price) AS Average_Price,
MIN(price) AS Minimum_Price,
MAX(price) AS Maximum_Price
FROM dbo.Listings
WHERE city IS NOT NULL
AND price IS NOT NULL
AND price > 0
GROUP BY city
ORDER BY Average_Price DESC;
```
Listings by Review Activity
```
SELECT l.listing_id, l.name, l.city,
COUNT(r.review_id) AS Total_Reviews
FROM dbo.Listings l
LEFT JOIN dbo.Reviews r
ON l.listing_id = r.listing_id
GROUP BY l.listing_id, l.name, l.city
ORDER BY Total_Reviews DESC
```
Review Activity by Year
```
SELECT YEAR([date]) AS Review_Year,
COUNT(*) AS Total_Reviews
FROM [dbo].[Reviews]
WHERE [date] IS NOT NULL
GROUP BY YEAR([date])
ORDER BY Review_Year
```
Measures used were:
Average Price
```Average Price = 
CALCULATE(
    AVERAGE(Listings[price]),
    Listings[price] > 0
)
```
Average Response Rate
```
Average Response Rate = AVERAGE(Listings[host_response_rate])
```
Cities Represented
```
Cities Represented = DISTINCTCOUNT(Listings[city])
```
Median Price
```
Median Price = 
CALCULATE(
    MEDIAN(Listings[price]),
    Listings[price] > 0
)
```
Maximum Price
```
Maximum Price = 
CALCULATE(
    Max(Listings[price]),
    Listings[price] > 0
)
```
Minimum Price
```
Minimum Price = 
CALCULATE(
    MIN(Listings[price]),
    Listings[price] > 0
)
```
Total Listings
```
Total Listings = DISTINCTCOUNT(Listings[listing_id])
```
Total Hosts
```
Total Hosts = DISTINCTCOUNT(Listings[host_id])
```
Total Review Records
```
Total Review Records = COUNT(Reviews[review_id])
```
Calculated Columns:
```
Capacity Band = 
SWITCH(
    TRUE(),
    Listings[accommodates] <= 2, "1-2 guests",
    Listings[accommodates] <= 4, "3-4 guests",
    Listings[accommodates] <= 6, "5-6 guests",
    Listings[accommodates] <= 10, "7-10 guests",
    "11+ guests"
)
```
```
Currency = 
SWITCH(
    Listings[city],
    "Bangkok", "THB",
    "Cape Town", "ZAR",
    "Hong Kong", "HKD",
    "Istanbul", "TRY",
    "Mexico City", "MXN",
    "New York", "USD",
    "Paris", "EUR",
    "Rio de Janeiro", "BRL",
    "Rome", "EUR",
    "Sydney", "AUD"   
)
```

### Data Visualization
### Insights
### Recommendations
### Limitations
