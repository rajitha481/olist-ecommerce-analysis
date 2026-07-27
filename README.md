# olist-ecommerce-analysis
Analysis of Olist e-commerce sales, delivery, and customer satisfaction.

## Business Question
Why do some product categories and regions drive repeat business while
others don't — and what should the company do about it?

## Live Dashboard
[View interactive dashboard on Tableau Public](https://public.tableau.com/app/profile/rajitha.muppidisetti/viz/OlistE-CommerceSalesDeliveryAnalysis/Dashboard1)

## Key Findings

1. **Delivery speed is the strongest driver of customer satisfaction.**
   Orders rated 5 stars arrived on average 13.4 days earlier than the
   estimated delivery date, compared to just 7.4 days early for 1-star
   orders — nearly double the early-delivery buffer for the happiest
   customers.

2. **Order volume is heavily concentrated in one state.**
   São Paulo (SP) accounts for 41,746 distinct orders, more than 3x the
   next-highest state, Rio de Janeiro (RJ) at 12,852 — the customer base
   is geographically concentrated rather than evenly distributed.

3. **Top two categories drive comparable order volume despite different
   price points.** "Health & Beauty" leads with 1,301,948 in total sales
   value, closely followed by "Watches & Gifts" at 1,254,323 — both are
   high-value categories, but likely driven by different purchase
   patterns.

## Recommendations

1. **Tighten delivery estimates or promote early delivery as a feature.**
   Since faster-than-expected delivery correlates strongly with higher
   review scores, the estimated delivery date may be set too
   conservatively. Sharpening the estimate or marketing "arrives early"
   could improve customer satisfaction without any operational change.

2. **Prioritize logistics investment in São Paulo before geographic
   expansion.** With SP driving roughly 3x the order volume of the next
   state, ensuring delivery reliability and seller capacity there
   protects the largest share of revenue before investing in
   acquisition in smaller, lower-volume regions.

## Tools Used
Python (Pandas, Matplotlib, Seaborn), Google Colab, Tableau Public

## Dashboard Screenshot
<img width="642" height="816" alt="Dashboard Screenshot" src="https://github.com/user-attachments/assets/9e038333-930d-44ae-8fb6-f07aaa1cacfe" />
