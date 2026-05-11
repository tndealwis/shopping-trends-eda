# Consumer Behavior & Shopping Trends EDA Analysis

Following is a comprehensive exploratory data analysis (EDA) project investigating customer shopping trends and sales performance. By analyzing consumer demographics, transaction details, and feedback, this project identifies key drivers of retail success and customer loyalty.

Dataset Used: https://www.kaggle.com/datasets/iamsouravbanerjee/customer-shopping-trends-dataset

---

## Tech Stack

- **Python**
- **Pandas**
- **Seaborn**
- **Matplotlib**
- **Jupyter Notebook**

---

## Key Findings & Insights

### 1. Customer Demographics
*   **Age Distribution:** The analysis categorizes shoppers into groups (e.g., 20-30, 30-40). Most customers fall within the adult demographic, with a balanced distribution across age groups.
    *   *Question answered:* What is the primary age demographic of our customers?
    <img width="1166" height="886" alt="image" src="https://github.com/user-attachments/assets/998d7174-8cb8-4351-8024-f2025cac874a" />

*   **Gender Split:** The dataset shows a specific breakdown of Male vs. Female shoppers, influencing category preferences.
    *   *Question answered:* Does gender significantly impact the volume of purchases?
    *   *(Insert Screenshot: Gender count plot)*
*   **Geographic Trends:** Customer density is mapped across various locations to identify high-reach regions.
    *   *(Insert Screenshot: Location distribution bar chart)*

### 2. Product & Category Performance
*   **Category Popularity:** Analysis of "Clothing", "Footwear", "Outerwear", and "Accessories".
    *   *Question answered:* Which product categories drive the most traffic, and does this vary by gender?
    *   *(Insert Screenshot: Category vs. Gender count plot)*
*   **Revenue Contribution:** The script calculates the mean and total purchase amounts per category.
    *   *(Insert Screenshot: Average purchase amount by category)*
*   **Product Specifics:** Identification of the most frequently purchased items, sizes, and colors.
    *   *(Insert Screenshot: Item/Color/Size count plots)*

### 3. Purchase Behavior & Preferences
*   **Payment & Shipping:** Credit Cards and PayPal are analyzed against other methods. Shipping preferences (Standard, Next Day, etc.) are also evaluated.
    *   *Question answered:* What is the most preferred payment method? Does shipping type affect customer satisfaction (ratings)?
    *   *(Insert Screenshot: Payment Method & Shipping Type distribution)*
*   **Purchase Frequency:** Insights into how often customers return (Weekly, Monthly, Annually, etc.).
    *   *(Insert Screenshot: Frequency of Purchases count plot)*

### 4. Impact of Incentives & Subscriptions
*   **Subscription Status:** Segmented analysis for "Subscribed" users reveals their specific item preferences and payment habits.
    *   *Question answered:* Are subscribers more likely to use promo codes or buy specific categories?
    *   *(Insert Screenshot: Subscribed users' item/payment preferences)*
*   **Discounts & Promos:** Evaluation of whether applying a discount or promo code significantly increases the average transaction value.
    *   *(Insert Screenshot: Discount/Promo impact on purchase amount)*

### 5. Customer Satisfaction (Review Ratings)
*   **Average Ratings:** Products are ranked by their average review ratings to identify quality issues or high-performing lines.
    *   *Question answered:* Which category receives the highest customer satisfaction?
    *   *(Insert Screenshot: Review Rating distribution or Category ratings)*

### 6. Seasonal Trends
*   **Seasonal Spending:** The analysis explores how "Purchase Amount" fluctuates between Spring, Summer, Fall, and Winter.
    *   *Question answered:* Which season sees the highest consumer spending, and which categories dominate each season?
    *   *(Insert Screenshot: Seasonal purchase behavior/Category count by season)*

### 7. Statistical Correlations
*   A correlation matrix examines the relationship between Age, Purchase Amount, Review Rating, and Previous Purchases.
    *   *Key Insight:* Identifying if older customers spend more or if higher frequency correlates with better ratings.
    *   *(Insert Screenshot: Correlation Heatmap)*

---

