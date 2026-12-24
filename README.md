# Bank Loan Analytics Dashboard (Power BI)
## Project Overview
This two-page Power BI dashboard analyzes 38,487 loan applications. It tracks how much was lent,
how much was repaid, and which loan purposes carry the most risk.

**Goal:** Help a lending team see how the loan portfolio is performing and where loans go bad.

## Dashboard Preview
### Summary Page
![Summary page](images/bank_loan_summary.png)

### Overview Page
![Overview page](images/bank_loan_overview.png)

## Key Metrics
| Metric | Value |
| Total Loan Applications | 38,487 |
| Total Funded Amount | $434.42M |
| Total Amount Received | $471.82M |
| Average Interest Rate | 12.05% |
| Average DTI Ratio | 13.33% |

### Good Loans vs Bad Loans
| Metric | Good Loans | Bad Loans |
| Share of Applications | 86.21% | 13.79% |
| Applications | 33,179 | 5,308 |
| Funded Amount | $369.34M | $65.08M |
| Amount Received | $434.76M | $37.06M |

- **Good loans** are fully paid or current.
- **Bad loans** are charged off, meaning the bank does not expect to be repaid.
- **DTI** (debt-to-income) compares a borrower's debt payments with their income.

## What the Dashboard Answers
| Question | Answer |
| What share of loans go bad? | 13.79% (5,308 of 38,487) |
| Which purpose has the highest bad loan rate? | Small Business (25.35%) |
| Which purpose has the lowest bad loan rate? | Car (9.79%) |
| Which purpose has the most applications? | Debt Consolidation (18.2K, about 47%) |
| How did applications change over the year? | They rose from 2.3K in January to 4.2K in December |
| Which loan term is most common? | 36 months (73.25%) |
| Which home ownership groups apply most? | Renters (18,391) and mortgage holders (17,159) |

## Key Insights
- **Small Business is the riskiest purpose.** Its bad loan rate is nearly twice the overall rate.
- **Debt Consolidation has the most bad loans.** Its rate (14.55%) is close to the overall rate,
   but its high volume means it accounts for about half of all bad loans.
- **Charged-off loans recovered about 57% of the amount funded** ($37.06M of $65.08M).
- **Charged-off loans had higher interest rates.** They averaged 13.9%, compared with 11.6% for fully paid loans.
- **Some high rates come from few loans.** Renewable Energy (18.09%) and Educational (15.87%) have only about 0.1K
  and 0.3K applications, so their rates should be read with care.

## Dashboard Features
- **Summary page:** key metrics, good and bad loan breakdown, and results by loan status
- **Overview page:** applications by month, term, home ownership and purpose, plus bad loan rate by purpose
- **Slicers:** Loan Purpose and Grade (A to G)
- **Buttons:** Reset Filters, and navigation between the two pages
- **Color meaning:** red marks bad loans or above-average risk, and blue-gray marks current loans or below-average risk

## My Contributions
I followed the tutorial for the base project, then made these changes:
- Added a Bad Loan Rate by Purpose chart in place of the state map,
  with colors showing which purposes are above or below the overall rate
- Replaced the purpose treemap with a ranked bar chart
- Redesigned the color scheme so that red marks bad loans, amber marks good loans and blue-gray marks current loans
- Regrouped the loan purposes from 14 to 10
- Documented the key insights and the data changes

## Tools Used
- Power BI Desktop
- DAX
- Microsoft Excel

## Dataset
This project uses a practice dataset from a Power BI bank loan tutorial by **Shakthi Sharma**.
It is used here for learning and portfolio purposes.

**Data notes:** Major Purchase, Moving, Vacation and Wedding loans were regrouped into other purposes,
and the dataset was reduced from 38,576 to 38,487 rows. Rates for the purposes that absorbed them reflect this change.

## Project Structure

bank-loan-analytics-dashboard-power-bi/
├── README.md
├── dashboard/
│   └── bank_loan_dashboard.pbix
├── data/
│   └── bank_loan_data.xlsx
└── images/
    ├── bank_loan_summary.png
    └── bank_loan_overview.png

## How to Use
1. Download `dashboard/bank_loan_dashboard.pbix`.
2. Open it in Power BI Desktop.
3. Use the slicers to explore the data.
4. Click **Reset Filters** to start again.

## Acknowledgements
Thanks to **Shakthi Sharma** for the original tutorial and dataset.

## Author
**Joseph S. Kpalay**
