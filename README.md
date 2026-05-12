# Customer Churn Prediction for Telecom Operators

## Purpose of this Repository

This repository provides a comprehensive machine learning solution for predicting customer churn in the telecommunications industry. Using Call Detail Records (CDR) data, this project helps telecom operators identify customers who are likely to leave their service, enabling proactive retention strategies.

Customer churn is a critical business metric for telecom companies. Acquiring a new customer costs 5-25 times more than retaining an existing one. By predicting which customers are at risk of churning, operators can:
- Implement targeted retention campaigns
- Offer personalized incentives to at-risk customers
- Improve customer service for dissatisfied users
- Reduce revenue loss from customer attrition
- Optimize marketing spend by focusing on high-value at-risk customers

## Uses and Applications

### Business Applications
- **Proactive Customer Retention**: Identify at-risk customers before they leave
- **Targeted Marketing**: Design personalized offers for customers showing churn signals
- **Customer Service Improvement**: Flag customers with high service call counts for priority handling
- **Revenue Protection**: Minimize revenue loss by reducing churn rates
- **Resource Optimization**: Allocate retention budgets efficiently to high-value customers

### Learning Objectives
- Understand telecom industry analytics and CDR data analysis
- Learn feature engineering techniques for time-series call data
- Explore classification algorithms for binary prediction problems
- Gain insights into real-world AI use cases in telecommunications
- Practice end-to-end ML pipeline development

## Dataset Description

This project uses a telecom customer analytics dataset containing Call Detail Records (CDR) with 101,173 customer records. The dataset captures customer behavior across different time periods and service usage patterns.

### Field Definitions (Telecom Perspective)

| Field Name | Description | Telecom Business Context |
|------------|-------------|-------------------------|
| **Phone Number** | Unique customer phone number | Primary identifier for customer accounts |
| **Account Length** | Number of months customer has been subscribed | Customer tenure/loyalty indicator. Longer tenure often correlates with lower churn |
| **VMail Message** | Total number of voicemail messages received | Indicates engagement with value-added services. Customers using voicemail tend to be more sticky |
| **Day Mins** | Total daytime calling minutes (typically 6 AM - 6 PM) | Peak hours usage. High usage may indicate business customers or heavy users |
| **Day Calls** | Number of daytime calls made | Frequency of peak-hour usage patterns |
| **Day Charge** | Total cost charged for daytime calls | Revenue contribution from peak hours. Calculated based on day rate per minute |
| **Eve Mins** | Total evening calling minutes (typically 6 PM - 12 AM) | Off-peak usage pattern. Helps understand customer calling preferences |
| **Eve Calls** | Number of evening calls made | Frequency of off-peak calling behavior |
| **Eve Charge** | Total cost charged for evening calls | Revenue from evening时段. Usually lower rates than daytime |
| **Night Mins** | Total nighttime calling minutes (typically 12 AM - 6 AM) | Late-night usage. May indicate specific customer segments or usage patterns |
| **Night Calls** | Number of nighttime calls made | Frequency of late-night calling |
| **Night Charge** | Total cost charged for nighttime calls | Revenue from night时段. Typically lowest rate period |
| **Intl Mins** | Total international calling minutes | Premium service usage. International callers are often high-value customers |
| **Intl Calls** | Number of international calls made | Frequency of international connectivity needs |
| **Intl Charge** | Total cost charged for international calls | High-margin revenue stream. International rates are typically premium |
| **CustServ Calls** | Number of calls made to customer service | **Critical churn indicator**. High counts suggest dissatisfaction, billing issues, or service problems |
| **Churn** | Target variable: TRUE if customer left, FALSE if retained | Binary classification target. TRUE = customer terminated service |

### Key Insights from Data Fields

1. **Time-based Usage Patterns**: The dataset separates calls into Day, Evening, and Night periods, allowing analysis of usage patterns that may correlate with churn.

2. **Usage vs. Cost**: Having both minutes and charges allows for rate analysis and identification of pricing sensitivity.

3. **Customer Service Indicator**: The `CustServ Calls` field is often a strong predictor of churn - customers who contact support frequently may be experiencing issues.

4. **Voicemail Engagement**: `VMail Message` indicates adoption of value-added services, which typically increases customer stickiness.

5. **International Usage**: Customers using international services represent a specific segment that may have different churn characteristics.

## Dataset Statistics

- **Total Records**: 101,173 customers
- **Features**: 16 input variables + 1 target variable
- **Target Distribution**: Binary classification (Churn: TRUE/FALSE)
- **Data Type**: Structured numerical data with categorical target

## Next Steps

This repository will guide you through:
1. Exploratory Data Analysis (EDA)
2. Data preprocessing and feature engineering
3. Model selection and training
4. Model evaluation and optimization
5. Deployment considerations

---

*This project is designed for learners interested in understanding AI/ML applications in the telecommunications industry.*
