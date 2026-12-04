# Final summary: Booking Data Analysis

This file explains the whole project in plain English: what it does, how it works, what I tried, and what the results are. The facts come from the notebook and the data in this repo.

## 1. Summary

- **Task:** Explore data from a stay-booking platform. Find what goes with a host who accepts a guest's request.
- **Data:** 2 files from 2014: `searches.tsv` (35,737 guest searches) and `contacts.tsv` (7,823 guest requests to hosts).
- **Type of project:** Exploratory data analysis. There is no trained model.
- **Main findings:** 60% of accepted requests became bookings. Guests from India had the lowest acceptance rate (15.8%). The search price had only a small link with acceptance.

## Words used in this file

| Word | Meaning |
|---|---|
| **Exploratory data analysis (EDA)** | Clean the data, make plots, and look for patterns. |
| **Request** | 1 message from a guest to a host about 1 stay. |
| **Acceptance rate** | Accepted requests divided by all requests, for 1 group (a country, a price band, or a month). |
| **Booking** | An accepted request that the guest paid for. |
| **Price band** | A range of the highest price that a guest set in the search filter, for example 0 to 100. |
| **Join** | Put 2 tables together by a shared column, here the guest ID. |

## 2. Final algorithm and model

- No machine-learning model. The method is data cleaning, grouping, and plots.
- **Key number:** The acceptance rate for each group.

## 3. Inputs and outputs

| | What it is |
|---|---|
| **Input** | `datasets/searches.tsv` and `datasets/contacts.tsv` (dates, guest counts, nights, price filter, country, host reply times). |
| **Output** | Plots and tables: search patterns, top 15 search countries, acceptance by country, acceptance by price band, and the request-to-booking rate. |

**1 real example.** The 1st row of `contacts.tsv` is a request for 2 guests, check-in 13 Oct 2014, check-out 15 Oct 2014, with 13 messages. It has an accept time and a booking time, so the code marks it `accepted = True` and booked. An output row of the country table is: India, acceptance 15.8% (138 of 874 rows).

## 4. Libraries and frameworks

- Python, pandas, NumPy
- Matplotlib and Seaborn (plots)
- Jupyter Notebook

## 5. Analysis pipeline

1. Load the 2 TSV files with pandas.
2. Change the date columns to real dates. Add an `accepted` column (True if the host accepted).
3. Leave out extreme values in the plots: searches with more than 20 nights (4.7%), more than 100 days of planning (9.4%), and price filters above 600.
4. Plot the search patterns: guests, nights, price filter, check-in month, and search date.
5. Join the requests to the searches by guest ID.
6. Group by price band and by country. Calculate the acceptance rate.
7. Keep only countries with at least 100 rows, so the rates are more stable.

## 6. How I checked the results

- **Minimum group size:** A country needs 100 or more rows. Rates from small groups change a lot by chance.
- **Effect of each cut:** For each extreme-value cut, I report how much data it removes (4.7% and 9.4%).
- **Weak point found later (checked on the data in this repo):** The join repeats rows. 1 guest can have many searches, so the 7,823 requests become 28,536 joined rows (about 3.6 rows for each request). The acceptance rate is 46.4% for each request, but 43.0% in the joined rows. So the country and price rates count active searchers many times. A rate for each request, with no repeats, is the correct next step.
- **Not done:** No statistical test (for example a confidence range) for the differences between countries or price bands.

## 7. What I tried

| Question | What I did | Result | What I learned |
|---|---|---|---|
| Where do searches come from? | Count searches by country | Top 3: Ireland (6,608), USA (5,811), UK (4,832) | The market is mostly Europe and the USA. |
| How many accepted requests become bookings? | Bookings divided by accepted requests | 59.9% | About 4 of 10 accepted guests do not book. |
| Does the search price change acceptance? | Acceptance rate by price band | 41% to 49% across price bands | Price has only a small link with acceptance. |
| Which countries have low acceptance? | Acceptance rate by country (100+ rows) | India 15.8%, Croatia 30.0%, Austria and Russia 34.7% | Country is a stronger signal than price. |
| When do guests check in? | Plots of accepted vs rejected requests by month | Oct, Nov and Dec requests | Season matters for planning. |

## 8. Problems and fixes

| Problem | Fix |
|---|---|
| Long tails (very long stays, very early planning, very high prices) hid the main patterns in the plots. | Leave out the extreme values in the plots, and report how much data each cut removes. |
| Small countries gave unstable rates. | Keep only countries with 100 or more rows. |
| Date columns loaded as text. | Change them to dates with `pd.to_datetime`. |
| The join repeats rows (see section 6). | Not fixed yet. Count each request once. |

## 9. How to repeat the result

| Item | What the repo has |
|---|---|
| Data | Both files are in [datasets/](datasets/). |
| Random seed | Not needed. The analysis has no random steps. |
| Library versions | Not fixed. There is no `requirements.txt` file. |
| Tests | No tests. |
| How to run | Open [Project 01.ipynb](Project%2001.ipynb). Change the data path to `datasets/` first, because the notebook points to a folder on my computer. |

## 10. Impact and results

| Result | Value | Source |
|---|---|---|
| Request-to-booking rate | 59.9% of accepted requests | [Project 01.ipynb](Project%2001.ipynb) |
| Lowest acceptance by country (100+ rows) | India 15.8% (138 of 874) | Same notebook |
| Acceptance by price band | 41.1% (0-100) to 48.6% (400-500) | Same notebook |

## 11. Lessons learned

- Clean the long tails before you read a plot.
- Use a minimum group size before you compare rates.
- A join between 2 tables can repeat rows. Check the row count after each join.
- Write each finding as a number, not only a plot.
