# NYC Taxi Data Analysis and Visualization Using Python

## 1. Project Objective

The objective of this project is to analyse NYC taxi trip data using Python libraries such as Pandas, NumPy, Matplotlib, and Seaborn.

The project focuses on understanding taxi fare patterns, trip distances, passenger payment preferences, pickup boroughs, and relationships between numerical variables.

Through data cleaning, exploratory data analysis (EDA), and data visualization, this project aims to identify useful patterns and business insights from taxi trip records.

## 2. Dataset Information

- **Dataset:** NYC Taxi Trips
- **Source:** Seaborn built-in `taxis` dataset
- **Original records:** 6,433
- **Records after cleaning:** 6,383
- **Total columns:** 14
- **Missing values after cleaning:** 0

### Tools and Libraries Used

- Python
- Pandas – Data manipulation and analysis
- NumPy – Numerical operations
- Matplotlib – Data visualization
- Seaborn – Statistical visualization

### Dataset Columns

The dataset includes pickup and drop-off dates, passenger count, trip distance, fare, tip, tolls, total amount, payment method, pickup and drop-off zones, and borough information.

## 3. Data Cleaning and Preprocessing

Before performing data analysis, the dataset was checked for missing values and incorrect data types.

### Steps Performed

**1. Loaded the dataset**

Loaded the NYC taxi dataset using Seaborn and converted it into a Pandas DataFrame.

**2. Checked dataset information**

Used `df.info()` and `df.shape` to understand the dataset structure, number of records, columns, and data types.

**3. Identified missing values**

Used `df.isnull().sum()` to identify missing values.

The following columns contained missing values:

- Payment: 44
- Pickup zone: 26
- Drop-off zone: 45
- Pickup borough: 26
- Drop-off borough: 45

**4. Handled missing values**

- Replaced missing payment values with the most frequently occurring payment method (mode).
- Removed rows with missing pickup or drop-off location information.

**5. Checked the final dataset**

After cleaning:
- Original records: 6,433
- Remaining records: 6,383
- Records removed: 50
- Missing values remaining: 0

**6. Checked date format**

The pickup column was already in datetime format, so no additional conversion was required.

### Python Code Used

```python
# Fill missing payment values with the mode
df["payment"] = df["payment"].fillna(df["payment"].mode()[0])

# Remove rows with missing location information
df = df.dropna(subset=[
    "pickup_zone",
    "dropoff_zone",
    "pickup_borough",
    "dropoff_borough"
])

# Check missing values
print(df.isnull().sum())

# Check updated dataset size
print("Updated Shape:", df.shape)
```

### Data Cleaning Result

The dataset was successfully cleaned, with 6,383 records and no remaining missing values. It was then ready for exploratory data analysis and visualization.

## 4. Exploratory Data Analysis and Data Visualization

Ten different visualizations were created using Matplotlib and Seaborn to explore taxi trip patterns and identify business insights.

### 4.1 Line Chart – Taxi Fare Over Time

**Objective:** Understand how taxi fares change over different pickup dates and times.

**Finding:**
The average taxi fare across 6,383 trips was approximately $12.87. The line chart helps visualize fare fluctuations over the observation period.

### 4.2 Bar Chart – Total Fare by Pickup Borough

**Objective:** Identify which pickup borough contributes the highest total fare.

**Results:**

| Borough | Total Fare |
|---|---:|
| Manhattan | $58,323.92 |
| Queens | $15,541.06 |
| Brooklyn | $6,227.48 |
| Bronx | $2,078.91 |

**Finding:**
Manhattan generated the highest total fare revenue, followed by Queens, Brooklyn, and the Bronx.

### 4.3 Pie Chart – Taxi Trips by Payment Method

**Objective:** Understand passenger payment preferences.

**Results:**

| Payment Method | Trips | Percentage |
|---|---:|---:|
| Credit Card | 4,588 | 71.88% |
| Cash | 1,795 | 28.12% |

**Finding:**
Credit card was the most popular payment method, accounting for approximately 72% of all taxi trips.

### 4.4 Histogram – Distribution of Taxi Trip Distance

**Objective:** Understand the distribution of taxi trip distances.

**Results:**

- Average distance: 2.99 miles
- Median distance: 1.65 miles
- Minimum distance: 0 miles
- Maximum distance: 36.70 miles
- 75% of trips were within 3.20 miles.

**Finding:**
Most taxi trips were relatively short, while a small number of trips covered much longer distances.

### 4.5 Box Plot – Tip Amount by Pickup Borough

**Objective:** Compare tip amounts across different pickup boroughs.

**Results:**

| Borough | Median Tip |
|---|---:|
| Manhattan | $1.86 |
| Bronx | $0.00 |
| Brooklyn | $0.00 |
| Queens | $0.00 |

**Finding:**
Manhattan had the highest median tip amount at $1.86. The other three boroughs had a median tip of $0.00.

### 4.6 Count Plot – Number of Taxi Trips by Borough

**Objective:** Identify the borough with the highest taxi pickup activity.

**Results:**

| Borough | Number of Trips |
|---|---:|
| Manhattan | 5,258 |
| Queens | 646 |
| Brooklyn | 380 |
| Bronx | 99 |

**Finding:**
Manhattan accounted for approximately 82.4% of all taxi pickups, making it the dominant pickup borough in the dataset.

### 4.7 Scatter Plot – Relationship Between Distance and Fare

**Objective:** Analyse the relationship between trip distance and fare amount.

**Result:**

- Distance and fare correlation: 0.947

**Finding:**
The scatter plot showed a very strong positive relationship between trip distance and fare. Longer trips generally had higher fares.

### 4.8 Heatmap – Correlation Between Numerical Variables

**Objective:** Understand relationships between distance, fare, tip, tolls, and total amount.

**Important Results:**

| Variable Relationship | Correlation |
|---|---:|
| Fare and Total | 0.97 |
| Distance and Fare | 0.95 |
| Distance and Total | 0.93 |
| Tip and Total | 0.65 |
| Tolls and Total | 0.69 |

**Finding:**
Fare and total had the strongest positive correlation, followed by distance and fare. This highlights the strong association between trip distance, fare, and total trip amount.

### 4.9 Pair Plot – Relationship Between Taxi Variables

**Objective:** Compare multiple numerical variables and identify patterns between them.

**Important Results:**

- Fare and total: 0.97
- Distance and fare: 0.95
- Distance and total: 0.93
- Tip and total: 0.65

**Finding:**
The pair plot highlighted strong positive relationships between distance, fare, and total trip amount. Tip amount showed a comparatively weaker relationship with distance.

### 4.10 Violin Plot – Fare Distribution by Payment Method

**Objective:** Compare taxi fare distributions between cash and credit card payments.

**Results:**

| Payment Method | Average Fare | Median Fare | Minimum | Maximum |
|---|---:|---:|---:|---:|
| Cash | $11.26 | $8.50 | $1.00 | $150.00 |
| Credit Card | $13.51 | $9.50 | $2.50 | $93.50 |

**Finding:**
Credit card trips had a higher average and median fare than cash trips. However, cash trips had a higher maximum fare.

## 5. Overall Business Insights

Based on the analysis of 6,383 cleaned NYC taxi trip records, the following insights were identified:

1. **High pickup activity in Manhattan:** Manhattan accounted for approximately 82.4% of all recorded taxi pickups.
2. **Higher fare contribution:** Manhattan generated the highest total fare amount of $58,323.92.
3. **Payment preference:** Approximately 71.88% of passengers used credit cards, while 28.12% used cash.
4. **Short-distance trips:** The median taxi trip distance was 1.65 miles, indicating that many trips were relatively short.
5. **Distance and fare relationship:** Trip distance and fare showed a strong positive correlation of 0.947.
6. **Tipping patterns:** Manhattan had the highest median tip amount at $1.86.
7. **Payment-based fare differences:** Credit card trips had a higher average fare ($13.51) than cash trips ($11.26).

## 6. Project Conclusion

This project provided practical experience in analysing and visualizing real-world taxi trip data using Python.

Data cleaning and exploratory data analysis were performed using Pandas and NumPy. Matplotlib and Seaborn were used to create ten different visualizations.

The analysis identified important patterns in taxi pickup locations, fare amounts, trip distances, payment methods, and tipping behaviour.

Through this project, I gained practical knowledge of data cleaning, data manipulation, exploratory data analysis, statistical correlation, and data visualization.

## 7. Skills Demonstrated

- Python programming
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Data Cleaning
- Exploratory Data Analysis (EDA)
- Data Visualization
- Statistical Analysis
- Business Insight Generation