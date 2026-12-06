# NYC Taxi Data Analysis and Visualization Using Python

## Project Overview

This project analyses NYC taxi trip data using Python to identify patterns in taxi fares, trip distances, payment preferences, pickup locations, and tipping behaviour.

The project includes data cleaning, exploratory data analysis (EDA), and 10 different data visualizations.

## Tools and Technologies

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- VS Code

## Dataset Information

- Dataset: Seaborn NYC Taxi Dataset
- Original Records: 6,433
- Records After Cleaning: 6,383
- Columns: 14
- Missing Values After Cleaning: 0

## Data Analysis and Visualizations

The project includes:

1. Line Chart – Taxi Fare Over Time
2. Bar Chart – Total Fare by Pickup Borough
3. Pie Chart – Payment Method Distribution
4. Histogram – Taxi Trip Distance
5. Box Plot – Tip Amount by Borough
6. Count Plot – Taxi Trips by Borough
7. Scatter Plot – Distance vs Fare
8. Heatmap – Correlation Analysis
9. Pair Plot – Numerical Variable Relationships
10. Violin Plot – Fare Distribution by Payment Method

## Key Business Insights

- Manhattan accounted for approximately 82.4% of taxi pickups.
- Manhattan generated the highest total fare amount of $58,323.92.
- Credit card payments accounted for 71.88% of trips.
- The median trip distance was 1.65 miles.
- Distance and fare had a strong positive correlation of 0.947.
- Credit card trips had a higher average fare than cash trips.

## Data Cleaning

- Identified missing values.
- Replaced missing payment values with the mode.
- Removed records with missing pickup and drop-off location information.
- Verified data types and dataset structure.

## Project Structure

```text
NYC-Taxi-Data-Analysis/
│
├── NYC_Taxi_Data_Analysis.py
├── NYC_Taxi_Data_Analysis_Report.md
├── README.md

```

## How to Run This Project

1. Clone or download this repository.
2. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn
```

3. Run the Python file:

```bash
python NYC_Taxi_Data_Analysis.py
```

## Skills Demonstrated

Python, Pandas, NumPy, Data Cleaning, Exploratory Data Analysis, Data Visualization, Statistical Analysis, and Business Insights Generation.