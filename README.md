# India Finance Toolkit

A small, privacy-first educational finance toolkit for Indian users, with English and Malayalam calculator labels and Indian rupee formatting.

## Calculators
- SIP: monthly contributions and assumed nominal annual return; shows estimated final value and gain or loss.
- EMI: fixed interest rate, monthly reducing-balance loan payment, total interest and repayment.
- Prepayment: compares baseline loan with a regular extra monthly payment, showing estimated interest savings and payoff time.

## Run locally
Download or clone this repository and open index.html in a modern web browser. No build, server, API keys, dependencies or internet connection are required. GitHub displays the source file, not the running app.

## Calculation assumptions
SIP assumes end-of-month payments with a constant nominal annual rate divided by 12. EMI assumes a fixed rate and equal month-end payments. Prepayment applies extra amounts to principal each month and keeps the contractual EMI unchanged until the final payment. Actual fees, taxes, penalties, inflation and lender-specific schedules are excluded. Illustrative only; not financial advice or guaranteed returns.

## Reference cases
Values are rounded to the nearest rupee in the interface.

| Scenario | Expected result |
| --- | ---: |
| SIP ₹1,000/month, 0%, 1 year | ₹12,000 |
| SIP ₹5,000/month, 10%, 10 years | ₹10,24,225 |
| EMI ₹1,20,000, 0%, 1 year | ₹10,000/month |
| EMI ₹5,00,000, 9%, 5 years | ₹10,379/month |
| Same loan, extra ₹2,000/month | 49 months, ₹24,879 estimated interest saved |

## Privacy
All computations run locally in the browser. The application does not transmit or persist inputs, use tracking scripts, or request sign-in. Use fictional amounts in bug reports.

## Status and roadmap
Initial private prototype. Planned: browser UI testing, accessible language controls and complete translations, visual repayment schedules, scenario comparison, and a decision on the open-source licence before any public release.
