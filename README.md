# Unit 3 – Part B (3 Marks)
## Q1. Define univariate analysis with an example.

**Answer:**

Univariate analysis is the statistical analysis of a **single variable** to understand its characteristics, such as distribution, central tendency, and variability.

**Example:** Analyzing the marks of 50 students by calculating the mean, median, and plotting a histogram.

## Q2. A dataset contains extreme values. Compare Mean, Median and Mode and identify the most suitable measure of central tendency with justification.

**Answer:**

| Measure | Description | Effect of Extreme Values |
|---|---|---|
| Mean | Arithmetic average | Highly affected |
| Median | Middle value | Not affected |
| Mode | Most frequent value | Least affected |

**Example:** Dataset: 10, 12, 15, 18, 100

- Mean = 31
- Median = 15
- Mode = None

**Justification:** Median is the most suitable measure because it is not influenced by extreme values or outliers.

## Q3. Describe measures of dispersion.

**Answer:**

Measures of dispersion indicate how widely data values are spread around the central value.

**Common measures:**

1. **Range:** Difference between maximum and minimum values.
   - Range = Maximum − Minimum
2. **Variance:** Average squared deviation from the mean.
3. **Standard Deviation:** Square root of variance.

**Conclusion:** Greater dispersion indicates more variability in the dataset.

## Q4. What is scaling? Why is it required?

**Answer:**

Scaling is the process of transforming numerical data into a common range, usually **0 to 1**.

**Formula (Min-Max Scaling):**

\[
X'=\frac{X-X_{\min}}{X_{\max}-X_{\min}}
\]

**Why is it required?**

1. Brings variables to the same scale.
2. Prevents large-valued features from dominating.
3. Improves distance-based algorithms like KNN and K-Means.
4. Helps speed up model convergence.

## Q5. Explain standardization with an example.

**Answer:**

Standardization transforms data so that it has a **mean of 0 and standard deviation of 1**.

**Formula (Z-score):**

\[
Z=\frac{X-\mu}{\sigma}
\]

Where:
- X = Data value
- μ = Mean
- σ = Standard deviation

**Example:**

- Marks = 80
- Mean = 70
- Standard deviation = 10

\[
Z=\frac{80-70}{10}=1
\]

**Interpretation:** The score is 1 standard deviation above the mean.

## Q6. Compare scaling and standardization. State the situations in which each technique is preferred.

**Answer:**

| Scaling | Standardization |
|---|---|
| Converts values to a fixed range (0–1). | Converts data to mean 0 and SD 1. |
| Uses Min-Max Scaling. | Uses Z-score normalization. |
| Sensitive to outliers. | Less sensitive to outliers. |
| Preferred when a fixed range is required. | Preferred when data needs to be centered around zero. |

**Conclusion:** Scaling is useful for distance-based algorithms, while standardization is useful when algorithms work better with centered data.

## Q7. What is inequality in data analysis?

**Answer:**

Inequality in data analysis refers to the **unequal distribution of values** among individuals or groups.

**Example:** Income distribution in a country, where a small number of people earn very high salaries while others earn low salaries.

**Importance:**

1. Helps identify income differences.
2. Measures the gap between rich and poor.
3. Supports financial planning and decision-making.

## Q8. Why is the median preferred for skewed data?

**Answer:**

The median is preferred for skewed data because it is **not affected by extreme values or outliers**.

**Reasons:**

1. It represents the middle value of the dataset.
2. It is resistant to unusually high or low values.
3. It gives a better representation of the typical value in skewed distributions.

**Example:** In income data, a few people may earn very high salaries. The median gives a more realistic typical income than the mean.

## Q9. A histogram of customer ages is highly right-skewed. Interpret the distribution and state two possible conclusions.

**Answer:**

A right-skewed distribution has most data values concentrated on the left side and a long tail towards the right.

**Interpretation:**

1. Most customers are young or middle-aged.
2. A small number of customers are much older, forming the right tail.

**Two conclusions:**

- The majority of customers belong to younger age groups.
- The mean age may be greater than the median because of a few higher age values.

## Q10. How does standard deviation help interpret data?

**Answer:**

Standard deviation measures how far data values are spread from the mean.

**Importance:**

1. **Low standard deviation:** Values are close to the mean.
2. **High standard deviation:** Values are widely spread from the mean.
3. Helps compare variability and consistency between datasets.

**Example:** If students' marks have a low standard deviation, their marks are more consistent. A high standard deviation indicates greater variation in marks.


# UNIT 4 – PART B (3 MARKS)

### 1. Define Bivariate Analysis.

Bivariate analysis is a statistical method used to study the relationship between **two variables**. It helps us understand how one variable changes with another variable.

**Example:** Studying the relationship between students' study hours and examination marks.

### 2. Explain the purpose of scatter plots.

A scatter plot is a graph used to show the relationship between two numerical variables. Each point represents a pair of values.

**Purposes:**
- Identifies positive or negative relationships.
- Shows patterns and trends.
- Helps identify outliers (extreme values).

**Example:** Comparing study hours and students' marks.

### 3. A survey collects Gender and Product Preference. Explain how a contingency table can be constructed and interpreted.

A contingency table is used to show the relationship between two categorical variables.

**Steps:**
1. Collect data about gender and product preference.
2. Create rows for gender and columns for product preference.
3. Count the number of responses in each category.

**Example:**

| Gender | Mobile | Laptop | Total |
|---|---:|---:|---:|
| Male | 20 | 10 | 30 |
| Female | 15 | 25 | 40 |
| **Total** | **35** | **35** | **70** |

**Interpretation:** More females prefer laptops, while more males prefer mobiles in this survey.

### 4. Describe percentage tables with an example.

A percentage table represents data in the form of percentages instead of actual counts. It helps compare different groups easily.

**Formula:**

Percentage = (Frequency / Total) × 100

**Example:** If 40 out of 100 students prefer online learning:

Percentage = (40 / 100) × 100 = 40%

Thus, 40% of students prefer online learning.

### 5. Differentiate between correlation and causation.

| Correlation | Causation |
|---|---|
| Shows a relationship between two variables. | Shows that one variable directly affects another. |
| Does not prove cause and effect. | Establishes a cause-and-effect relationship. |
| Example: Ice cream sales and temperature increase together. | Example: Higher temperature can increase ice cream demand. |

**Conclusion:** Correlation does not always mean causation.

### 6. A scatter plot contains several extreme observations. Explain how resistant lines improve data interpretation.

A resistant line is a line that is less affected by extreme values or outliers.

**Importance:**
- Reduces the influence of extreme observations.
- Shows the general trend of the data.
- Provides a more reliable understanding of the relationship between two variables.

**Example:** In a salary dataset, a few people with very high salaries may affect the ordinary trend line. A resistant line gives a better view of the general relationship.

### 7. How can scatter plots identify relationships?

Scatter plots identify relationships by showing the pattern of points between two numerical variables.

**Types of relationships:**
1. **Positive correlation:** Both variables increase together.
2. **Negative correlation:** One variable increases while the other decreases.
3. **No correlation:** No clear relationship exists between the variables.

**Example:** Study hours and marks may show a positive relationship.

### 8. Discuss the importance of analysing two variables together.

Analysing two variables together is important because it helps understand their relationship and identify patterns.

**Importance:**
- Identifies positive and negative relationships.
- Helps compare two variables.
- Supports better decision-making.
- Helps identify unusual values and trends.

**Example:** Analysing age and blood pressure helps understand how blood pressure changes with age.

### 9. Interpret a simple contingency table.

A contingency table displays the frequency of two categorical variables in rows and columns. It helps compare categories and understand their relationship.

**Example:**

| Gender | Tea | Coffee | Total |
|---|---:|---:|---:|
| Male | 20 | 10 | 30 |
| Female | 10 | 20 | 30 |
| **Total** | **30** | **30** | **60** |

**Interpretation:**
- 20 males prefer tea.
- 20 females prefer coffee.
- The table shows differences in beverage preferences between males and females.

### 10. A healthcare dataset contains Age and Blood Pressure. Explain how bivariate analysis helps identify relationships between these variables.

Bivariate analysis helps study the relationship between **age and blood pressure** in healthcare data.

**Steps:**
1. Collect age and blood pressure values from patients.
2. Use a scatter plot to display the relationship.
3. Calculate correlation to identify the strength and direction of the relationship.

**Example:** If blood pressure increases as age increases, it indicates a positive correlation.

**Conclusion:** This analysis helps healthcare professionals understand patterns and support health monitoring.



# UNIT 5 – PART B (3 MARKS)

### 1. Define Multivariate Analysis.

Multivariate analysis is a statistical method used to study **three or more variables at the same time**. It helps identify relationships and patterns among multiple variables.

**Example:** Analysing students' marks based on study hours, attendance, sleep hours and practice time.

### 2. Explain the characteristics of time series data with suitable examples.

Time series data is a collection of observations recorded over a period of time in a specific order.

**Characteristics:**
1. **Time-based:** Data is recorded at regular intervals.
2. **Trend:** Shows a long-term increase or decrease.
3. **Seasonality:** Repeated patterns occur at specific intervals.
4. **Variation:** Data may change due to unexpected events.

**Example:** Daily temperature, monthly sales and yearly rainfall.

### 3. Explain time-based indexing.

Time-based indexing means using date and time as an index to arrange and access time series data.

**Importance:**
- Organizes data in chronological order.
- Helps select data for a particular date or period.
- Supports time-based operations like filtering and resampling.

**Example:** Using dates such as 01-01-2026, 02-01-2026 and 03-01-2026 as an index for daily temperature records.

### 4. Describe resampling in time series.

Resampling is the process of changing the frequency of time series data from one time interval to another.

**Types:**
1. **Downsampling:** Converts higher-frequency data into lower-frequency data.
2. **Upsampling:** Converts lower-frequency data into higher-frequency data.

**Example:** Converting daily sales data into monthly sales by calculating the total sales for each month.

### 5. Why is data cleaning important in TSA?

TSA (Time Series Analysis) is used to analyse data recorded over time. Data cleaning is important because it improves data quality and accuracy.

**Importance:**
- Removes duplicate and incorrect records.
- Handles missing values.
- Corrects invalid timestamps and inconsistent formats.
- Improves the reliability of analysis and forecasting.

**Example:** Filling missing hourly temperature values before analysing weather data.

### 6. Explain the characteristics of time series data.

Time series data has the following main characteristics:

1. **Trend:** Long-term upward or downward movement in data.
2. **Seasonality:** Repeated patterns at fixed time intervals.
3. **Cyclic variation:** Long-term fluctuations without a fixed period.
4. **Irregular variation:** Unexpected changes caused by random events.

**Example:** Monthly sales may increase during festival seasons and decrease during other months.

### 7. Explain how introducing a third variable helps reveal hidden relationships in multivariate analysis with an example.

Introducing a third variable helps identify hidden relationships between two variables. It explains how another factor may influence their relationship.

**Example:** Ice cream sales and drowning cases may both increase during summer. Temperature is the third variable because higher temperature increases ice cream sales and swimming activities.

Thus, the third variable helps explain the relationship more clearly.

### 8. Explain grouping in time series analysis.

Grouping is the process of arranging time series data into specific time periods or categories for easier analysis.

**Examples:**
- Grouping daily sales by month.
- Grouping hourly temperature by day.
- Grouping monthly revenue by year.

**Importance:**
- Makes data easier to understand.
- Helps compare different time periods.
- Identifies trends and patterns.

### 9. How is time series data visualized?

Time series data is commonly visualized using graphs to understand changes over time.

**Common methods:**
1. **Line chart:** Shows trends over time.
2. **Bar chart:** Compares values across time periods.
3. **Area chart:** Shows changes and overall magnitude over time.

**Example:** A line chart can display monthly sales from January to December.

### 10. A weather dataset contains hourly observations with missing timestamps. Explain the preprocessing steps required before performing time series analysis.

Preprocessing is the process of preparing raw data before analysis.

**Steps:**
1. **Convert timestamps:** Change date and time values into a proper datetime format.
2. **Sort data:** Arrange observations in chronological order.
3. **Handle missing timestamps:** Identify missing hours and insert the required time records.
4. **Handle missing values:** Fill missing temperature values using interpolation or other suitable methods.
5. **Remove duplicates:** Delete repeated records.

**Example:** If 2 PM temperature is missing, interpolation can estimate its value using nearby observations.

These steps help improve the accuracy of weather time series analysis.
