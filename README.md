# Supermarket Sales Data Analysis and Visualization

## 📌 Project Overview
This project analyzes a supermarket sales dataset to extract insights into customer behavior, branch performance, product trends, and financial metrics. The analysis is supported by statistical summaries and visualizations to tell a data-driven story.

## 📊 Dataset Description
The dataset contains **1,000 transactions** with the following columns:

| Column | Description |
|--------|-------------|
| Invoice ID | Unique identifier for each transaction |
| Branch | Store branch (A, B, C) |
| City | City of the branch (Yangon, Naypyitaw, Mandalay) |
| Customer type | Member or Normal |
| Gender | Male or Female |
| Product line | Category of product sold |
| Unit price | Price per unit |
| Quantity | Number of units purchased |
| Tax 5% | Tax applied (5%) |
| Total | Total transaction amount |
| Date | Date of transaction |
| Time | Time of transaction |
| Payment | Payment method (Cash, Ewallet, Credit card) |
| cogs | Cost of goods sold |
| gross margin percentage | Fixed at 4.761905% |
| gross income | Gross income from sale |
| Rating | Customer satisfaction rating (1-10) |

## 📈 Key Findings

### 1. **Basic Statistics**
- **Average unit price**: $55.67
- **Average quantity per transaction**: 5.51
- **Average rating**: 6.97/10
- **Gross margin percentage** is constant across all transactions: **4.76%**

### 2. **Branch Performance**
| Branch | Avg Unit Price | Avg Total | Avg Rating |
|--------|----------------|-----------|------------|
| A      | $54.78         | $312.35   | 7.03       |
| B      | $55.66         | $319.87   | 6.82       |
| C      | $56.61         | $337.10   | 7.07       |

- **Branch C** has the highest average total and unit price.
- **Branch A** has the highest customer rating.

### 3. **Gender-Based Insights**
- **Female customers** shop more frequently than male customers.
- Female customers also tend to give **higher ratings** compared to males.

### 4. **Product Trends**
- **Health and beauty** products are among the most popular across all branches.
- **Electronics accessories** see strong sales, particularly from male customers.

### 5. **Correlation Insights**
- Most financial variables (unit price, quantity, total, cogs, gross income) show strong positive correlation.
- **Customer rating** has a weak negative correlation with other variables, suggesting it is influenced by non-financial factors.

## 📉 Visualizations Included
- **Bar chart**: Comparison of shopping frequency by gender
- **Histogram**: Distribution of unit prices
- **Summary tables**: Branch-wise and gender-wise analysis
- **Correlation matrix** (implied from analysis)

## 🧠 Business Implications
- Female customers are a key demographic for loyalty and marketing.
- Branch C shows strong sales performance, possibly due to location or product mix.
- Health and beauty is a high-performing category.
- Member customers tend to pay less tax over time, suggesting benefits of membership programs.

## 🛠 Tools & Techniques
- Data aggregation and grouping
- Statistical summary (mean, std, min, max, percentiles)
- Basic data visualization (bar charts, histograms)
- Correlation analysis

## 👨‍💻 Author
**Ajay Santhosh Kavitha Veeramani**  
Student ID: 23024049

## 📄 Report
The full analysis is available in the PDF: `Data handling and visualization Report.pdf`

---
*This project is for educational purposes as part of a data analysis and visualization course.*
