# Telecom churn analysis

> Exploratory analysis of 3,333 telecom customers to find which plans and behaviours go with customers leaving, using pandas alone.

[![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/josemotta84/telecom-churn-analysis/blob/main/Entrega_Guia_2.ipynb)

## The problem

Keeping a customer is cheaper than winning a new one. Before building any churn model, a telecom company needs to know which signals in its own data separate customers who leave from those who stay, and which of those it can act on.

## Approach

- **Data:** `telecom_churn.csv`, 3,333 customers and 21 columns: state, account length, international and voicemail plans, day/evening/night/international minutes, calls and charges, customer service calls, and churn. No missing values.
- **Method:** pandas filtering, grouping and aggregation to compare churners with non-churners on plans, tenure, usage, cost and support contact.

## Findings

| Segment | Churn rate |
|---|---|
| All customers | 14.5% |
| International plan: yes / no | **42.4%** / 11.5% |
| Voicemail plan: yes / no | 8.7% / 16.7% |
| More than 3 customer-service calls / 3 or fewer | **51.7%** / 11.3% |

- **Support calls are the clearest warning sign.** Customers who called support more than three times churned at about half, over four times the rate of everyone else. That is an early, cheap-to-monitor trigger for a retention offer.
- **International plan customers churn at nearly three times the base rate,** which points at the plan's pricing or value rather than at the customers.
- **Heavy daytime users churn more:** 207 average day minutes for churners vs. 175 for those who stay, and $35.18 vs. $29.78 in day charges. Night usage and call counts barely differ.
- **Tenure does not matter:** average account length is 102.7 for churners vs. 100.8 for stayers (correlation 0.02).

## What I'd do differently

- **Compare rates, not shares.** The notebook's support-call comparison reports what share of churners fall in each group (28.6% vs. 71.4%), which mostly reflects group size. The churn *rate* within each group, shown in the table above, is the number that answers the question. I recalculated it from the same CSV for this README.
- **Test the differences.** A chi-square test on plans and a t-test on day minutes would show which gaps are bigger than chance.
- **Take it to a model.** These findings are the feature shortlist for a churn classifier; the natural next step is a logistic regression or gradient-boosted model scored on recall for churners.

## Run it

Click **Open in Colab** above and run all cells. The data loads straight from this repository. To run locally:

```bash
git clone https://github.com/josemotta84/telecom-churn-analysis.git
cd telecom-churn-analysis
pip install -r requirements.txt
jupyter notebook Entrega_Guia_2.ipynb
```

The notebook narrative is in Spanish; code and outputs are left as originally run. `Entrega_Guia_2.html` is a static export with all outputs.

## Stack

Python · pandas

## Credits

Group project for the MSc in Data Science at Universidad EAN, with Oscar Armando Gavidia.

---
MIT License · [Jose Motta](https://github.com/josemotta84)
