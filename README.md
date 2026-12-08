# Grad Careers: What Drives Profit per Order

![Effect of each factor on profit per order](profit-drivers.png)

Grad Careers sells career services (mentoring, resume writing, LinkedIn profiles, interview prep and networking) across Australia. Using linear regression on 1,000 orders from 2024, I looked at which services, states, order statuses and sales agents are linked to higher or lower profit per order.

## Data

- 1,000 orders from 2024, with 14 columns.
- Used as inputs: service category (6), state (8), order status (4), sales agent (5) and quantity ordered.
- Target: profit per order in AUD. In the source file this column is labelled "Total Profit (GMROI)", but it's gross profit per order.
- Removed: customer names, IDs and order date. Sale price, provider expense and margin were also removed because profit is calculated directly from them (profit = sale price × (1 − margin)).

The dataset belongs to Grad Careers and isn't included in this repo.

## Method

1. Stripped stray spaces from column names. One of them, `'Sale Price '`, had hidden the price column from the drop step (see "What I learned").
2. One-hot encoded the categorical columns, dropping the first category of each as the baseline.
3. Split the data into 80% training and 20% test (`random_state=42`).
4. Fitted a linear regression with scikit-learn.
5. Plotted the coefficients to show how much each factor adds to or takes from profit per order, compared with its baseline category.

## Results

Each bar in the chart shows the estimated difference in profit per order compared with a baseline: Interview Prep for services, ACT for states, Cancelled for order status, and Agent A for sales agents.

- **Service type matters most.** Interview Prep earns the most per order. Every other service earns between about $160 and $255 less, with Resume + LinkedIn Profile lowest (about $255 less) and Mentoring next (about $210 less).
- **State matters much less.** WA (about +$55) and VIC (about +$43) earn the most compared with ACT. NSW, NT and TAS are close to ACT.
- **Sales agents differ by under $45 per order**, which is small next to the gaps between services.
- **In Progress orders earn about $65 less** than the baseline, likely because profit isn't fully recorded until an order is delivered.

## What this means for the business

- Mentoring is the most-booked service, but it earns noticeably less per order than Interview Prep. It's worth reviewing Mentoring's pricing or provider cost before pushing it harder in marketing.
- Interview Prep could be promoted as an add-on, since it earns the most per order.
- State-level differences are small, so pricing doesn't need to change by state.

## What I learned

My first version looked far too accurate, and it was: the column `'Sale Price '` had a trailing space, so my drop list (`'Sale Price'`) silently skipped it. The model was predicting profit from price. After stripping the column names and adding a check that fails if any price or cost column is still in the features, I got the real picture above.

## Limitations

- One year of data and 1,000 orders.
- Doesn't include customer details, marketing spend or seasonality.
- Linear regression shows associations, not causes, and these are point estimates without significance testing.
- Cancelled orders still carry a profit value in the source data.
- Sales agents are anonymised as Agent A to E.

## Files

- `Profit_Drivers.ipynb`: data cleaning, model and charts
- `profit-drivers.png`: coefficient chart

Tools: Python (pandas, scikit-learn, matplotlib, seaborn), Google Colab


