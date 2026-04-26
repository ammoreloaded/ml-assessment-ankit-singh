## B1. Problem Formulation
(a) ML Problem Definition

This problem can be formulated as a supervised machine learning regression problem.

# Target Variable:
items_sold (number of items sold per store per month)

# Input Features:
Store attributes: store_size, location_type, competition_density
Promotion details: promotion_type
Temporal features: month, seasonality, festival indicators, weekends
Customer/behavioral proxies: footfall, historical sales trends

# Type of ML Problem:
Regression, because the target variable is continuous (number of items sold).

# Justification:
The goal is to predict a numeric outcome (sales volume) based on multiple influencing factors. This makes regression the most suitable approach rather than classification.

==========================================
(b) Why Items Sold is Better than Revenue

# Using items sold (sales volume) is more reliable than total revenue because:

Revenue can be distorted by pricing strategies (e.g., heavy discounts reduce revenue but increase volume)
Promotions directly impact quantity sold rather than price per item
Volume better reflects customer response to promotions

# Broader Principle:
This illustrates that the target variable should align closely with the business objective. In this case, the goal is to evaluate promotion effectiveness, which is better captured by customer purchase behavior (volume) rather than monetary outcomes influenced by external factors like pricing.

==================================
(c) Alternative Modelling Strategy

# Instead of a single global model, a better approach would be:

Segmented or Hierarchical Modelling
Separate models for urban, semi-urban, and rural stores
Or include interaction features between store type and promotion

# Justification:
Different store types respond differently to promotions due to customer demographics, purchasing power, and competition. A single model may average out these effects and reduce prediction accuracy.


#######################################################################################################
## B2. Data and EDA Strategy
(a) Data Joining and Dataset Design

# The four tables would be joined as follows:

transactions → base table (contains sales data)
Join with store attributes using store_id
Join with promotion details using promotion_id or time reference
Join with calendar table using transaction_date

# Final Dataset Grain:
One row = one store per month

# Aggregations:

Total items sold per store per month
Average basket size or transaction count
Monthly promotion applied
Count of weekend/festival days

================
(b) EDA Strategy
Promotion vs Sales Plot (Boxplot or Bar Chart)
Compare average items sold across promotion types
Helps identify which promotions are generally effective
Sales Trend Over Time (Line Chart)
Identify seasonality and trends
Helps create time-based features
Correlation Heatmap
Identify relationships between variables like footfall, competition, and sales
Helps in feature selection
Store Segmentation Analysis
Compare sales across location types (urban vs rural)
Helps justify segmentation strategy

# Impact on Modelling:
These analyses guide feature engineering (e.g., adding seasonality features), help detect multicollinearity, and inform whether separate models are needed.

================
(c) Handling Promotion Imbalance

Since 80% of transactions have no promotion:

# Impact:

Model may become biased toward “no promotion” scenarios
Poor learning of promotion effectiveness

# Mitigation Steps:

Use balanced sampling or weighting
Ensure sufficient representation of all promotion types
Possibly model promotion effect separately


#######################################################################################################
## B3. Model Evaluation and Deployment
(a) Train-Test Split and Evaluation

# Approach:

Use time-based split (train on earlier months, test on latest months)

Why not random split?

Random split can cause data leakage (future data influencing past predictions)
Violates real-world prediction conditions

# Evaluation Metrics:

RMSE (Root Mean Squared Error): Penalizes large errors more
MAE (Mean Absolute Error): Easy to interpret, average error
R² Score (optional): Explains variance captured by model

# Interpretation:

Lower RMSE/MAE → better prediction accuracy
Important to minimize large errors for business decisions

====================================
(b) Explaining Model Recommendations

To explain why different promotions are recommended for the same store:

Use feature importance analysis
Check which features influence predictions in each scenario:
Month/seasonality (e.g., December = festive demand)
Customer behavior trends
Store-specific factors

# Communication to Business:

Example:
December → Loyalty Points works due to repeat buying during festive season
March → Flat Discount works due to price sensitivity

This helps translate model outputs into business-friendly insights.

========================
(c) Deployment Strategy

1. Model Saving

Save trained model using joblib or pickle

2. Data Preparation

At start of each month:
Collect latest store + calendar + promotion data
Apply same preprocessing pipeline

3. Prediction

Feed new data into saved model
Generate promotion recommendations for each store

4. Monitoring

Track:
Prediction vs actual sales
Error metrics over time
Detect model drift (performance degradation)

5. Retraining Strategy

Retrain model periodically (e.g., quarterly)
Or when performance drops beyond threshold


### Final Insights ###

The success of this solution depends not just on model accuracy but on alignment with business context, proper data design, and continuous monitoring, ensuring that recommendations remain relevant over time