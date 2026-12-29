# What delivery time should we promise customers?

**Question:** What delivery time should we show customers so that about 9 in 10 orders arrive within it?

**Answer in short:** Show the model's estimate plus 7 minutes (11 in heavy rain or the Old City). On the test orders, on-time arrivals rose from 51% to 89%.

## Data
One row is one delivery: 2,000 rows, 9 columns, 5 January to 28 June 2026. This is made-up practice data from the Workora task kit. Weather is empty in 53 rows and traffic in 40.

## Run it
1. Put `delivery_promise.ipynb` and `ds_delivery_times_v1.csv` in one folder (in Colab, upload the CSV to the Files panel).
2. On your own computer: `pip install -r requirements.txt notebook`, then `jupyter notebook`.
3. Run every cell from the top.

## Method
Linear regression, built on the oldest 1,600 orders and tested on the newest 400. The extra minutes are the 90th percentile of past errors (5-fold cross-validation on the 1,600), rounded up, for each of the two groups.

## Results
| What | Result |
|---|---|
| Average miss, model | 5.1 minutes |
| Average miss, one time for every order | 9.0 minutes |
| On time, estimate only | 51% |
| On time, estimate plus extra minutes | 89% |
| On time, heavy rain or Old City | 83% |

Slides: [slides.pdf](slides.pdf). Summary: [one_page_summary.pdf](one_page_summary.pdf).

## Limits
- Made-up data: test on real orders before any launch.
- Heavy rain and Old City orders fall short of the 9 in 10 target (83%); only 32 test orders were in heavy rain.
- Nothing on kitchen delays, or on whether longer promises reduce orders.
- Do not use these estimates to rate or penalise riders.

## Files
| File | What it is |
|---|---|
| delivery_promise.ipynb | the analysis and charts |
| ds_delivery_times_v1.csv | the data |
| requirements.txt | packages and versions |
| slides.pdf | five-slide deck |
| one_page_summary.pdf | summary for a manager |
| slide3.png, slide4.png | charts used in the deck |
