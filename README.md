# END-TO-END NYC YELLOW TAXI ANALYSIS PROJECT

## INTRODUCTION

New York City’s yellow taxis are more than a mode of transportation — they are a living reflection of the city’s rhythm, showing how millions of people move through urban life every day.

In this portfolio project, I analyzed over 35 million NYC Yellow Taxi rides from January to December 2024 to uncover patterns in revenue, payment behaviors, trip distributions, and geographic activity.

This analysis demonstrates a full end-to-end data workflow: from cleaning raw data using DuckDB, to exploring and aggregating it with Pandas, visualizing patterns with Matplotlib and Seaborn, and mapping urban movement with GeoPandas and Folium.

Raw dataset: 
- [NYC_Taxi_Data)]( https://www.nyc.gov/site/tlc/about/tlc-trip-record-data.page)
- [Data Dictionary]( https://www.nyc.gov/assets/tlc/downloads/pdf/data_dictionary_trip_records_yellow.pdf)

## PROJECT OBJECTIVES

Analyze NYC Yellow Taxi trip data (2024) to uncover key trends in revenue, trip volume, and passenger behavior:

- Identify temporal patterns: daily, weekly, and hourly trip distribution.
- Explore payment methods and their adoption over the year.
- Map geographic hotspots for pickups and dropoffs across NYC zones.
- Evaluate fare structure by rate code and its impact on revenue.
- Provide actionable insights for fleet management, urban mobility, and operational planning.

## DATA CLEANING & PREPROCESSING

Handling millions of rows required efficient filtering to ensure only valid and realistic trips remained.

Using DuckDB inside Jupyter Notebook, I applied the following query:

**SQL Filtering Logic:**
   
- WHERE

    tpep_pickup_datetime < tpep_dropoff_datetime

    AND datediff('minute', tpep_pickup_datetime, tpep_dropoff_datetime) BETWEEN 1 AND 180

    AND passenger_count > 0 AND passenger_count < 6

    AND trip_distance > 0 AND trip_distance < 100

    AND fare_amount >= 2.5

    AND total_amount > 0

    AND fare_amount <= total_amount

After cleaning, I joined with taxi zone lookup data and used GeoPandas to retrieve latitude/longitude coordinates for visualization.

**Explanation of each condition**:

- tpep_pickup_datetime < tpep_dropoff_datetime: Ensures trips have valid timestamps and no negative duration.
- datediff('minute', tpep_pickup_datetime, tpep_dropoff_datetime) BETWEEN 1 AND 180: Removes extremely short (<1 min) or unusually long (>3 hours) trips that are likely errors or outliers.
- passenger_count > 0 AND passenger_count < 6: Excludes trips with zero passengers or unrealistically high counts.
- trip_distance > 0 AND trip_distance < 100: Filters out zero-distance trips or extremely long trips unlikely in NYC.
- fare_amount >= 2.5: Enforces the NYC minimum fare rule.
- total_amount > 0: Removes trips with zero total revenue.
- fare_amount <= total_amount: Ensures logical consistency — fare cannot exceed total charged amount (including tips and fees).

This process ensured high-quality, reliable data for meaningful insights

## EXPLORATORY DATA ANALYSIS & VISUALIZATION

Below are the key visualizations created using Matplotlib, Seaborn, and Folium.

### MONTHLY REVENUE TRENDS

Before analyzing individual trips or zones, it’s important to understand how NYC Yellow Taxi revenue fluctuated across the year.

![NYC Yellow Taxi Monthly Revenue in 2024](Visualization/01_Monthly_Revenue_Trend.png)

- Revenue trends upward but fluctuates seasonally: spring gains, summer drops, and strong recovery in fall
- Peaks in Sep, Oct, corresponding to tourist seasons and holidays
- Revenue dips in January and February, reflecting post-holiday slowdowns and winter weather effects

### PAYMENT METHOD

Payment behavior reflects rider preferences and urban digital adoption.

Which payment method is most used? How does this change across the year?

![NYC Yellow Taxi Payment Method](Visualization/02_Payment_Percentage.png)

- Credit card payments dominate (~86%)
- Credit card and cash are the main payment methods, showing similar seasonal fluctuations as revenue.

### NYC TAXI ACTIVITY

**Borough**

Which borough is the main place of operation?

- Manhattan dominates NYC Yellow Taxi activity, representing about 90% of total trip, followed by Queens and Brooklyn
- Queens and Brooklyn have fewer rides than Manhattan but deliver strong revenue contributions.

**Sevives Zone**

Which service zone is the main place of operation?

- Yellow zone dominates NYC Yellow Taxi activity, representing about 87.26% of total trip, followed by Airports and Boro Zone.
- Airport areas handle about 8.69% of trips yet contribute over 23.11% to total revenue.

**Pickup & Dropoff Zones**

Analyzing where passengers start and end their rides provides insights into urban hotspots and underserved areas.

![Top 10 Highest & Bottom of Pickup & Dropoff](Visualization/03_Top_10_Highest_Lowest.png)

- Top pickup/dropoff zones: Upper East Side, Midtown, JFK Airport dominate (~1.5–2M trips each).
- Airports lead pickups: JFK and LaGuardia in top 10 pickups; JFK also high for dropoffs.
- Low-activity zones: Great Kills, Rossville, Freshkills Park (<10K trips), mostly outer boroughs.
- Symmetric hotspots: Upper East Side, Midtown, Times Square high in both pickup and dropoff.
- Cemeteries & parks: Green-Wood Cemetery, Freshkills Park among lowest for both.
- Busy zones indicate high demand, while low-density zones may highlight residential or low-traffic neighborhoods.

**Time Activity**

Which day has the most trips?

Taxi activity varies by day of the week and time of day, reflecting commuting and lifestyle patterns.
Understanding these patterns is critical for drivers and fleet management.

![NYC Yellow Taxi Trip by Days](Visualization/04_Trip_by_Days.png)

- Trips remain stable midweek but decline on weekends and Mondays, reflecting lower travel demand.

**Heatmap**

Understanding hour-of-day patterns helps in scheduling and forecasting
Rush hours, nightlife, and weekend behavior influence taxi demand.

![Heatmaps Hour of The Days](Visualization/05_Heatmap_Hour_of_The_Day.png)

- Peak taxi pickups: Evenings 17:00–22:00 across all days, darkest red (~300K–400K pickups).
- Weekday pattern: Mon–Fri show consistent high demand 07:00–23:00, especially 18:00–20:00.
- Weekend shift: Sat & Sun peak later (~20:00–22:00) with lower daytime activity.
- Morning rush: Moderate demand 07:00–09:00 on weekdays, weaker on weekends.
- Late night surge: Strong pickups 21:00–23:00, particularly Fri & Sat.
- Lowest activity: Early mornings 01:00–05:00 daily, lightest yellow (<50K).

**Fare Analysis by Rate Code**

![NYC Yellow Taxi Fare Amount by Ratecode](Visualization/06_Fare_Amount_by_Ratecode.png)

- Standard rate accounts for ~90% of trips; JFK leads special ratecodes.
- High-fare ratecodes (e.g., Negotiated, Newark) have very low volume.

**Geographic Distribution of Trips**

Mapping pickups and dropoffs provides visual insight into urban movement.

[NYC Yellow Taxi Pickup Maps](Visualization/07_folium_pickup_maps.html)

[NYC Yellow Taxi Dropoff Maps](Visualization/08_folium_dropoff_maps.html)

- Midtown Manhattan and airports are pickup hotspots
- Dropoffs spread to residential boroughs, tourist sites, and business districts
- Geospatial mapping can inform dynamic dispatch and urban planning decisions

## KEY INSIGHTS

- Revenue peaks in summer and holiday months
- Card payments dominate, with cash relevant for specific demographics
- Manhattan and airports are the busiest zones
- Weekday commuting drives most trips, weekends slightly lower
- Hourly and geographic patterns provide operational insights for fleet management

## CONCLUSION

This project illustrates a full-cycle data analysis:
- Large-scale dataset handling (35M rows) with DuckDB
- Data cleaning and enrichment with Pandas and GeoPandas
- Exploratory analysis using Matplotlib, Seaborn
- Interactive geospatial mapping with Folium

The analysis captures New York City’s pulse — every trip tells a story of mobility, tourism, and urban behavior.

## SKILLS DEMONSTRATED

- **Data Wrangling:** Efficient filtering and aggregation of 35M+ rows.
- **SQL Optimization:** Using DuckDB for fast analytical queries.
- **Data Visualization:** Creating meaningful insights via Matplotlib, Seaborn, and Folium.
- **Geospatial Analysis:** Integrating GeoPandas for coordinate mapping.
- **Storytelling with Data:** Transforming complex datasets into actionable insights.

## CHALLENGES FACED

- Handling **large datasets (35M+ rows)** without exceeding memory limits.
- Cleaning **inconsistent or erroneous trip** records efficiently.
- Ensuring **spatial joins and map visualizations** remained accurate at city scale.
- Balancing **performance and readability** when querying in DuckDB and converting to Pandas.

## TECHNOLOGIES USED

- **Python Libraries:** Pandas, DuckDB, GeoPandas, Matplotlib, Seaborn, Folium
- **Environment:** Jupyter Notebook
- **Dataset:** NYC Yellow Taxi Trip Data (Jan–Dec 2024, ~35M rows)

## CONTACT

I'm passionate about data analysis and always open to feedback or opportunities!
- **LinkedIn:** [My profile](https://www.linkedin.com/in/nguyen-huan/)
- **Email:** nguyenlexuanhuan@gmail.com
- **Medium:** [Medium blog](https://medium.com/@nguyenlexuanhuan)

Star this repo if you find it useful! 🌟 Contributions and suggestions are welcome!
