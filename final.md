# Final summary: Booking Data Analysis

This file explains the whole project in plain English: what it does, how it works, what I tried, and what the results are. The facts come from the notebook and the data in this repo.

## 1. Summary

- **Task:** Explore booking data from a stay-booking platform. Find what goes with a host who accepts a guest's request.
- **Data:** 2 files from 2014: `searches.tsv` (what guests searched for) and `contacts.tsv` (7,823 guest requests to hosts).
- **Type of project:** Exploratory data analysis (EDA). EDA means: clean the data, make plots, and look for patterns. There is no trained model.
- **Main findings:** 60% of accepted requests became bookings. Guests from India had the lowest acceptance rate (15.8%). Search price had only a small link with acceptance.

## 2. Final algorithm and model

- No machine-learning model. The method is data cleaning, grouping, and plots.
- **Key metric:** Acceptance rate = accepted requests / all requests, for each group (country, price band, month).

## 3. Inputs and outputs

| | What it is |
|---|---|
| **Input** | `datasets/searches.tsv` and `datasets/contacts.tsv` (dates, guest counts, nights, price filter, country, host reply times). |
| **Output** | Plots and tables: search patterns, top 15 search countries, acceptance by country, acceptance by price band, request-to-booking rate. |

## 4. Libraries and frameworks

- Python, pandas, NumPy
- Matplotlib and Seaborn (plots)
- Jupyter Notebook

## 5. Analysis pipeline

1. Load the 2 TSV files with pandas.
2. Change the date columns to real dates. Add an `accepted` column (True if the host accepted).
3. Leave out extreme values in the plots: searches with more than 20 nights (4.7%), more than 100 days of planning (9.4%), and price filters above 600.
4. Plot the search patterns: guests, nights, price filter, check-in month, search date.
5. Join the contacts to the searches by guest ID.
6. Group by price band and by country. Calculate the acceptance rate.
7. Keep only countries with at least 100 requests, so the rates are reliable.

## 6. What I tried

| Question | Result | What it taught me |
|---|---|---|
| Where do searches come from? | Top 3: Ireland (6,608), USA (5,811), UK (4,832) | The platform's market is mostly Europe and the USA. |
| How many accepted requests become bookings? | 59.9% | About 4 of 10 accepted guests do not book. |
| Does the search price change acceptance? | 41% to 49% across price bands | Price has only a small link with acceptance. |
| Which countries have low acceptance? | India 15.8%, Croatia 30.0%, Austria and Russia 34.7% | Country is a stronger signal than price. |
| When do guests check in? | Plots of Oct, Nov and Dec requests, accepted vs rejected | Season matters for planning. |

## 7. Problems and fixes

| Problem | Fix |
|---|---|
| Long tails (very long stays, very early planning, very high prices) hid the main patterns in the plots. | Cut the extreme values and report how much data each cut removed. |
| Small countries gave unstable rates. | Keep only countries with 100 or more requests. |
| Date columns loaded as text. | Change them to dates with `pd.to_datetime`. |
| The data path in the notebook is a folder on my computer. | Not fixed yet. Change the path to `datasets/` before you run it. |

**Not proven (a guess):** The country and price rates use the joined table. 1 guest request can join to many searches. So a guest with many searches counts many times. A rate per request, without repeats, is the next check.

## 8. My own contribution

All commits in this repo are mine. The source of the dataset (for example, a take-home task) is not recorded in the repo.

## 9. Impact and results

| Result | Value | Source |
|---|---|---|
| Request-to-booking rate | 59.9% of accepted requests | [Project 01.ipynb](Project%2001.ipynb) |
| Lowest acceptance by country (100+ requests) | India 15.8% (138 of 874) | Same notebook |
| Acceptance by price band | 41.1% (0-100) to 48.6% (400-500) | Same notebook |
| Business impact | Not recorded in the repo | - |

## 10. Lessons learned

- Clean the long tails before you read a plot.
- Use a minimum group size before you compare rates.
- A join between 2 tables can repeat rows. Check the row count after each join.
- Write each finding as a number, not only a plot.
