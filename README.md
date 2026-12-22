# customer_behavior_analysis
End-to-end data analytics project using Python, PostgreSQL, SQL, and Power BI to analyze customer shopping behavior and generate business insights.
# Customer Shopping Behavior Analysis

## 1. Project Overview

This project focuses on analyzing customer shopping behavior using transactional data from 3,900 purchases across different product categories.

The objective is to understand customer purchasing patterns, spending trends, product preferences, discount usage, and subscription behavior.

The project follows an end-to-end data analytics workflow, starting from data loading and cleaning in Python to SQL-based business analysis and interactive dashboard development in Power BI.

## 2. Dataset

The dataset contains **3,900 rows and 18 columns** with information about customer demographics, purchasing details, and shopping preferences.

**Key Features:**
- Customer Information: Age, Gender, Location
- Purchase Details: Item Purchased, Category, Purchase Amount
- Shopping Behavior: Discount Applied, Previous Purchases, Purchase Frequency
- Customer Feedback: Review Rating
- Other Details: Subscription Status, Shipping Type, Payment Method

Missing values in the Review Rating column were handled during data cleaning.

## 3. Tools & Technologies Used

| Tool | Purpose |
|---|---|
| Python | Data loading, cleaning and EDA |
| Pandas | Data manipulation and preprocessing |
| Jupyter Notebook | Python development |
| PostgreSQL | Database management and SQL analysis |
| SQL | Business queries and data analysis |
| Power BI | Interactive dashboard and visualization |

## 4. Project Workflow

### Step 1: Data Loading & Exploration (Python)
- Imported the dataset using Pandas.
- Explored dataset structure and data types.
- Used summary statistics to understand the data.
- Identified missing values and potential inconsistencies.

### Step 2: Data Cleaning & Preparation
- Handled missing review ratings using category-wise median imputation.
- Standardized column names using snake_case.
- Created new features such as age_group and purchase_frequency_days.
- Removed redundant columns.
- Prepared the cleaned dataset for database analysis.

### Step 3: Database Integration
- Connected Python with PostgreSQL.
- Loaded the cleaned dataset into the PostgreSQL database.
- Prepared structured data for SQL analysis.

### Step 4: SQL Business Analysis
Performed SQL queries to answer key business questions:

- Which gender contributes more revenue?
- Who are the high-spending customers using discounts?
- Which products have the highest ratings?
- How does shipping type affect average purchase amount?
- How do subscribers and non-subscribers differ in spending?
- Which products depend more on discounts?
- How can customers be segmented into New, Returning, and Loyal?
- What are the top-selling products in each category?
- What is the relationship between repeat purchases and subscriptions?
- Which age group contributes the highest revenue?

### Step 5: Power BI Dashboard
Created an interactive dashboard to visualize important business metrics and customer behavior.

Dashboard includes:
- Total Number of Customers
- Average Purchase Amount
- Average Review Rating
- Subscription Status Distribution
- Revenue by Product Category
- Sales by Product Category
- Revenue by Age Group
- Sales by Age Group
- Interactive filters for customer and purchase attributes

## 5. Dashboard Results

The Power BI dashboard provides a visual overview of customer shopping patterns.

**Key Metrics:**
- Total Customers: 3.9K
- Average Purchase Amount: $59.76
- Average Review Rating: 3.75
- Loyal Customers: 3,116
- Returning Customers: 701
- New Customers: 83

**Key Findings:**
- Male customers generated higher total revenue than female customers.
- Express shipping had a higher average purchase amount than Standard shipping.
- Young Adult customers contributed the highest revenue among age groups.
- The Loyal customer segment represented the largest customer group.
- Product ratings and discount usage revealed opportunities for better product positioning and promotional strategies.

## 6. Business Recommendations

Based on the analysis, the following recommendations were identified:

- **Increase Subscriptions:** Offer exclusive benefits to encourage subscriptions.
- **Improve Customer Loyalty:** Introduce rewards for repeat customers.
- **Optimize Discount Strategies:** Review discount policies to balance sales and profitability.
- **Promote Popular Products:** Highlight highly rated and best-selling products.
- **Targeted Marketing:** Focus campaigns on high-revenue customer segments.

## 7. How to Run the Project

Follow these steps to reproduce the analysis:

**Step 1: Clone the Repository**

```bash
git clone https://github.com/your-username/customer_behavior_analysis.git
```

**Step 2: Navigate to the Project Folder**

```bash
cd customer_behavior_analysis
```

**Step 3: Install Required Python Libraries**

```bash
pip install pandas numpy sqlalchemy psycopg2-binary jupyter
```

**Step 4: Run the Jupyter Notebook**

```bash
jupyter notebook
```

Open the project notebook and execute the cells to perform data loading, cleaning, and exploratory data analysis.

**Step 5: PostgreSQL Analysis**

- Create a PostgreSQL database.
- Connect the cleaned dataset to PostgreSQL.
- Execute the SQL queries provided in the project files.

**Step 6: Power BI Dashboard**

- Open the Power BI `.pbix` file.
- Configure the database connection if required.
- Explore the interactive dashboard and visualizations.

## 8. Project Outcome

This project demonstrates practical knowledge of the end-to-end data analytics process, including data extraction, data cleaning, exploratory data analysis, SQL querying, database integration, dashboard development, and business insight generation.

It showcases the ability to transform raw customer transaction data into meaningful insights that support data-driven business decisions.

---

**Author:** Disha Agrawal

**Project Type:** Data Analytics

**Technologies:** Python | SQL | PostgreSQL | Power BI
