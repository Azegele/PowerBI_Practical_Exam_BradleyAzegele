# PowerBI Practical Exam - Bradley Azegele

## Project Overview
Analysis of AdventureWorks sales data using PowerBI Service on macOS.

## Live Report
🔗 [Interactive Report Link](https://app.powerbi.com/view?r=eyJrIjoiZWVjMzgxMjctM2FiMi00MTM5LTgzZTktN2QwYjlmNTk1YzBiIiwidCI6IjE2ZDgzZWU2LTI1NGEtNDY5ZC1hNmNjLTU0ZTJjYTIzMTNlNyIsImMiOjh9)

## Screenshots
![Sales Overview](screenshots/sales-overview.png)
![Product and Customer Analysis](screenshots/product-analysis.png)
![Data Model](screenshots/model-view.png)


## Key Insights
- Electronics contributed 42% of total sales
- Q4 consistently shows 25% higher sales than other quarters
- Top 10 customers represent 35% of total revenue
- Profit margins average 28% across all categories

## Challenges Addressed
- **PowerBI Online Limitations:** Pre-processed complex transformations in Excel
- **Mac Compatibility:** Used browser-based solution exclusively, PowerBi online only supports 8 sheets (see ![DataImport Screenshot](screenshots/DataImport.png))
- **Free Account Sharing:** Implemented "Publish to Web" for public access

## Assumptions & Limitations
- Sales forecast assumes linear trend continuation
- Data filtered to remove records before 2018
- RLS implementation simplified due to online platform constraints

## Technical Specifications
- **Platform:** PowerBI Service (Browser-based)
- **OS:** macOS (Intel)
- **Browser:** Chrome 127+
- **Data Source:** AdventureWorks Excel format
