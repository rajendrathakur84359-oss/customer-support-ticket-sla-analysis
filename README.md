# Customer Support Ticket & SLA Analysis — Python Pandas

![Customer Support Dashboard](dashboard.png)

## About the Project
This project checks how fast a customer support team replies to customers and solves their problems.

## Data
- 2,800 synthetic customer support tickets from Kaggle
- This is practice data, not real customer data.

## Tools Used
- Python Pandas in Google Colab
- Functions used: read_csv, head, shape, isnull, mean, groupby, value_counts and plot

## SLA Rule
First response within 60 minutes and resolution within 24 hours. Taking longer than either limit is counted as an SLA breach.

## Key Numbers
- Total tickets: 2,800
- Average first response: 123 minutes
- Average resolution: 36.6 hours
- Reopened tickets: 49.5%
- Low customer satisfaction: 73.6%
- SLA breach: 92.5%

## Key Insights
1. Support response and resolution are much slower than the SLA rule.
2. About half the tickets were reopened, which shows problems were not solved properly the first time.
3. Most customers gave low satisfaction.
4. Account tickets took longest to resolve (about 37.7 hours), but category and channel differences were small.

## Files
- `Customer-Support-Ticket-SLA-Analysis.ipynb` — Python notebook with code and output
- `dashboard.png` — dashboard preview
- `customer_support_ticket_resolution_satisfaction.csv` — dataset

## Limitation
This is synthetic practice data. Strong business decisions should not be made from this dataset alone.
