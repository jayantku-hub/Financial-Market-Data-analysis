**AI Financial Market Data Analysis**

Overview
This project analyzes a synthetic dataset containing daily financial market data for major AI companies: OpenAI, Google, and Meta. The analysis focuses on understanding R&D spending, AI revenue, stock impact, and their interrelationships over time.

Data Description
The dataset includes the following columns:

Date: Date of the record.
Company: Name of the company (OpenAI, Google, Meta).
R&D_Spending_USD_Mn: Research and Development spending in USD Millions.
AI_Revenue_USD_Mn: AI-related revenue in USD Millions.
AI_Revenue_Growth_%: Percentage growth of AI revenue.
Event: Specific AI-related events (e.g., product launches, policy updates).
Stock_Impact_%: Percentage impact on the company's stock price.
Year: Extracted year from the 'Date' column.
Analysis and Visualizations
1. R&D Spending by Company
This plot shows the total R&D spending (in USD Billions) for each company.

R&D Spending by Company

2. AI Revenue by Company
This plot displays the total AI revenue (in USD Billions) for each company.

AI Revenue by Company

3. Combined R&D Spending and AI Revenue
This visualization combines the R&D spending and AI revenue for all companies, allowing for a direct comparison.

Combined R&D Spending and AI Revenue

4. Date-wise Average Stock Impact
This line plot illustrates the average stock impact across all companies over the years.

Date-wise Average Stock Impact

5. Stock Impact for Individual Companies
These plots show the daily stock impact for OpenAI, Google, and Meta separately.

OpenAI Stock Impact

Google Stock Impact

Meta Stock Impact

6. AI Revenue Growth Over Time
This scatter plot shows the AI Revenue Growth percentage for all companies over the entire period.

AI Revenue Growth Over Time

7. AI Revenue Growth Year-by-Year (Individual Companies)
These plots detail the AI revenue growth percentage year-by-year for each company.

OpenAI AI Revenue Growth

Google AI Revenue Growth

Meta AI Revenue Growth

8. Correlation Heatmap
This heatmap visualizes the correlations between the numerical columns in the dataset.

Correlation Heatmap

9. Yearly Expenditure vs. Revenue
These plots show the total R&D spending and AI revenue year-by-year, both individually and combined.

Yearly Expenditure

Yearly Revenue

Combined Yearly Expenditure and Revenue

10. Pair Plot of Columns
This pair plot shows the relationships between all numerical columns in the DataFrame.

Pair Plot

11. Event Impact Analysis
This section identifies specific events that led to the maximum stock impact for each company and visualizes the yearly average stock impact.

Yearly Average Stock Impact on Events

12. GPT-4 Impact on Stock
This plot specifically highlights the stock impact around the GPT-4 release event.

GPT-4 Impact on Stock

Key Findings
R&D Spending & AI Revenue: Google leads significantly in R&D spending and AI revenue, followed by Meta, and then OpenAI. This suggests a strong correlation between investment in R&D and revenue generation in the AI sector.
Stock Impact: The average stock impact shows fluctuations over the years, with notable peaks. Specific events, such as the GPT-4 release by OpenAI, had a substantial positive impact on stock prices, demonstrating the market's sensitivity to major AI product announcements.
AI Revenue Growth: All companies show a general upward trend in AI revenue growth over the years, indicating a growing AI market. OpenAI, despite lower overall revenue, exhibits periods of high growth, especially in later years.
Correlations: A strong positive correlation exists between R&D spending and AI revenue, as expected. Stock impact shows weak correlations with most other variables, suggesting it's influenced by specific events rather than continuous trends in R&D or revenue growth.
Expenditure vs. Revenue: Both R&D expenditure and AI revenue have consistently increased year-by-year, with revenue growth often outpacing expenditure, particularly in later years.
