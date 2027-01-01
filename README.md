# Complaint dashboard demo

An interactive dashboard about consumer complaints to US financial companies, and about a model that routes each complaint to the right team.

**Open it: https://tush16ar555.github.io/complaint-dashboard-demo/**

- **Overview and Trends:** 1.26 million public complaints, March 2015 to February 2024, by product, issue, company and state.
- **Operations:** 20,000 past complaints that were sent through the routing service to test it.
- **Model quality:** how often the model is right, and what another cut-off would change.
- **Drift:** whether newer complaints still look like the ones the model learned from.

This is a saved copy with fixed numbers. It contains no complaint text. Reviewing cases, reading single complaints and live system health need the running service, which is not part of this demo.

The model shown is ModernBERT, a language model trained further on 974,000 of these complaints. On 140,534 newer complaints it routes 81% without a person, and 94% of those go to the right product. Source of the complaints: the public [Consumer Complaint Database](https://www.consumerfinance.gov/data-research/consumer-complaints/) of the US Consumer Financial Protection Bureau. Complaints are consumers' own statements and are not verified. A company with many complaints may simply have many customers.
