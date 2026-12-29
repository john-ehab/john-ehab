Team Leader in medical insurance claims audit at Digital Business Systems (DBS Mena).

The work is claims: auditing what providers bill against policy terms and adjudication rules, working out why claims get rejected, and finding where the cost actually leaks.

I do that in SQL, Python and Power BI, mostly turning claim-level extracts into something a manager or a provider can act on.

# John Ehab

I lead the medical insurance claims audit team at Digital Business Systems (DBS Mena), which runs the Al-Dawaa service centre in Egypt. I work on NPHIES claims from Cairo: adjudication, denials, provider billing behaviour, and the quality of the data underneath all of it. I came into this from pharmacy, and most of my working day is spent deciding whether a claim, a provider or an extract can be trusted.

The projects below are how I answer that question in code: public data where the question can be asked in the open, generated data where the real extract cannot be published, so anyone can check the working.

**[claims-rejection-report](https://github.com/john-ehab/claims-rejection-report)** — The weekly rejection report my team works from, rebuilt on fully synthetic data and served as a static page: **[open the live dashboard](https://john-ehab.github.io/claims-rejection-report/)** and it runs in the browser, nothing to install. Six cards across the top, payer and rejection-reason breakdowns, a treemap of rejected value by item, and the two things an auditor asks first: how fast each payer responds, and how much of the rejected value is still inside the resubmission window.

**[claims-audit-analytics](https://github.com/john-ehab/claims-audit-analytics)** — Of every dollar Medicare is billed, how much is allowed, how much is paid, and where should an audit team look first? SQL carries the analysis, Python drives the pipeline, Excel holds a review pack with a decision column, and the Power BI page is specified rather than shipped.

**[retail-customer-analytics](https://github.com/john-ehab/retail-customer-analytics)** — Who actually buys from a retailer, and how much of the revenue depends on a handful of customers? Two years of invoices, a concentration curve, and a segmentation a commercial team would recognise.

**[medicare-drug-spend](https://github.com/john-ehab/medicare-drug-spend)** — Where medicine spending concentrates, by drug and by state, and how much of the bill is price rather than volume. Thirty six drugs out of 3,607 carry 45% of the $276bn, and most of that money sits in the corner where high price meets high volume.

## Elsewhere

LinkedIn is the best way to reach me: https://www.linkedin.com/in/john-ehab-bpharm
