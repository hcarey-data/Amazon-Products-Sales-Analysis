# AMAZON PRODUCTS SALES DATASET 2023 ANALYSIS PROJECT

## Overview

This analysis deals with Amazon products sold in the UK in the year 2023. There are different types of products sold which are divided into six main-categories: clothing, baggage & luggage, electronics, home & kitchen, men's shoes, accessories. The goals of this project are to find the company's performance selling these products and who are the most value customers and customer groups. Another important objective is to determine adequate pricing for future sales and which customers are most likely to churn.

The dataset is divided into three tables that store the amazon products, customers, and orders information. After the data is adequately cleaned and explored, an additional descriptive analysis is performed. Later, recency, frequency, and monetary (RFM) analysis is used to find amazon customers that are most valued. Customers are also divided into cohorts to find their monthly account performance and average order value (AOV).

## Additional Information

This dataset and its associated tables can be found at: https://kaggle.com/datasets/980aa8083a36468cdc61095984b578a50f4f9dd649bb421227a239c0e195bb3a. The notebooks work with these
tables by first cleaning them and then performing the analysis.

## Sales Figures and Product Performance

Amazon made approximately 35.9 million pounds in total sales for 2023.

![Total Sales](images/total_sales.png)

Accessories was their highest performing main category out of all products sold with £6,891,785 in sales, while
clothing products performed the worst with £5,136,918 in sales.

![Main Product Category Performance](images/Main_Product_Category_Performance.png)

Amazon's total sales per month dropped from January to February and stayed consistent until April. Sales then rose steadily until August. There was then a drastic drop all the way until October. From there, sales sharply rose all the way until the end of the year.

![Total Sales Per Month](images/Total_Sales_Per_Month.png)

From a quarterly standpoint, sales performance is shown to steadily climb all throughout the year. There was a fairly even distribution of sales from each main category, with accessories again beating the others by a small percentage.

![Percentage of Sales by Main Category](images/Percentage_of_Sales_by_Main_Category.png)

Amazon sold around 552,000 products total in 2023, with many of those products priced between £25 and around £80. From the beginning of 2023 to the end, the customer churn rate reduced more and more steadily over time. Customers were leaving the company less as the year continued.

![Monthly Churn Rate](images/Monthly_Churn_Rate.png)

By contrast, the customer retention rate continued to increase with each passing month.

![Monthly Retention Rate](images/Monthly_Retention_Rate.png)

A slight correlation was found between product price and the customer's rating for that product. The lower a product was in price, the higher its rating was on average (understandably). By contrast, no relationship was found between a product's discount and a customer's product rating.

To understand why sales dropped between August and October while rising during the middle of the year and also at the end, a diagnostic analysis is performed using recency, frequency, and monetary (RFM) scores and cohort division. Once these scores are obtained, a heatmap visualization displays the total amount of sales that customers with the same scores drew in for Amazon. This can help stakeholders better understand their customer groups and where high-value lies.

![RFM Heatmap](images/RFM_Heatmap.png)

In the cohort analysis, customers are divided into cohorts (groups) based on when they signed up for their account. The amount of people signing up for an account steadily rose from the beginning all the way to the middle of 2023, where it then dropped until around November, it again rose at the end of the year.

![Customer Amount per Cohort](images/Customer_Amount_per_Cohort.png)

This could explain the sales fluctuations discovered earlier in this analysis. Since more people were signing up for an account and thus increasing product viewership and exposure, sales rose as well. The opposite is the same when sign-ups dropped. The average order value (AOV) per cohort was between £70 and £80 for the entire year.

## Regression Modeling

Linear and logistic regression models were used to help the company determine correct pricing given independent factors as well as which customers were most likely to churn. If the current price set is in relation to the ratings, number of ratings, and actual price, once that relationship is discovered, the best product price can be determined under similar circumstances. A customer's number of purchases, total monetary value, and favorite season can all be independent factors that can determine whether or not they will churn. This data used to train the logistical regression model and thus produce binary churn results that can be useful in the future.

## Conclusion

Amazon made many sales with this customer base in the UK. Based on the churn and retention rate measurements, the company is in a good ability to hold on to the majority of its customers. For the year 2024, it should prioritize advertising its accessories since they performed the best last year. It should also pitch more offers and advertisements to customers who have a recency score of 5 and a frequency score of 5, since that group performed the best. To prevent a massive drop in monthly sales around August, it could help to try to increase new customer sign ups right afterward. An average lowering in price by around £5 could show an increase in general ratings if not by one point. With the regression models, stakeholders can know what price to adjust the products to get similar results for 2024. They can also know which customers are most likely to churn and which are likely to stay.
