# Dialysis Access Innovation Stakeholder Value Simulator

## Project Summary

This portfolio project models the potential stakeholder value of a hypothetical needle-reducing dialysis access innovation. It separates value across three perspectives: dialysis clinic operations, device manufacturer economics, and payer coverage value.

The project was inspired by dialysis access workflow challenges, but it does **not** use confidential company data and does **not** make clinical, reimbursement, or regulatory claims about any real product. It is a scenario-based healthcare product analytics model built with public data context and transparent assumptions.

## Why This Model Separates Stakeholders

A single ROI number can be misleading in medtech because value, cost, and revenue are often distributed across different stakeholders.

- **Clinic:** receives workflow, throughput, labor, and routine cannulation supply upside.
- **Manufacturer:** captures device/procedure reimbursement revenue while bearing product, support, and commercialization costs.
- **Payer / health system:** evaluates whether incremental reimbursement is justified by lower total cost of care, better patient outcomes, and stronger coverage evidence.

## Key Payer Coverage Upgrade

The payer view no longer treats the full new product reimbursement as an entirely new cost. It uses an incremental framework:

```text
Incremental reimbursement cost =
adopted patients x max(new product reimbursement - existing pathway reimbursement, 0)
```

Then it compares that incremental cost against total cost of care savings:

```text
Payer net value =
short-term event savings
+ long-term access intervention savings
+ hospitalization savings
+ missed-session acute care savings
+ catheter-risk reduction value
+ care management savings
+ value-based care upside
- incremental reimbursement cost
```

This better reflects how payers think about coverage: not "is the device expensive?" but "compared with the current pathway, does the product improve outcomes and reduce total cost of care enough to justify coverage?"

## Dashboard Pages

- **Overview:** stakeholder story and summary KPIs
- **Assumptions:** interactive scenario inputs
- **Clinic Value:** workflow, capacity, labor, routine supply savings, and retention
- **Manufacturer Value:** reimbursement revenue, variable cost, commercial cost, and gross profit
- **Payer Coverage:** incremental reimbursement versus total cost of care savings
- **Workflow:** current access workflow versus innovation scenario workflow
- **Coverage Readiness:** payer evidence requirements and coverage scorecard
- **Model Logic:** plain-English formulas
- **Sources:** public context sources and disclaimer

## Public Context Sources

- [USRDS Annual Data Report](https://usrds-adr.niddk.nih.gov/)
- [CDC NHSN Dialysis Component](https://www.cdc.gov/nhsn/dialysis/index.html)
- [CMS ESRD Prospective Payment System](https://www.cms.gov/medicare/payment/prospective-payment-systems/end-stage-renal-disease-esrd)
- [National Kidney Foundation Hemodialysis](https://www.kidney.org/kidney-topics/hemodialysis)
- [NICE HealthTech Programme Manual](https://www.nice.org.uk/process/pmg48/chapter/methods-for-guidance-produced-in-the-nice-healthtech-programme)

## Copyright and Use

Copyright © 2026 Andi Wang. All rights reserved.

This project is shared for portfolio review purposes only. No part of this project may be copied, reused, redistributed, or presented as another person's work without written permission.

## Disclaimer

This dashboard is for analytics portfolio demonstration only and is not a clinical, regulatory, reimbursement, coverage, or investment recommendation.


