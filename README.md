# India Logistics Infrastructure Project Tracker

**Excel-based MIS dashboard for selected freight and logistics infrastructure projects in India**  
Reporting snapshot: **27 November 2026** · Prepared by Harsh Kumar

This independent portfolio project demonstrates how a Project Management Unit (PMU) or advisory team can monitor project status, schedule slippage, cost information, milestones, risks and follow-up actions using public information.

> **Important:** This is an independent portfolio case study, not an official Government of India, MoRTH, NHAI, DFCCIL, NHLML or port-authority dashboard. Some project-level inputs are derived from public reporting, estimates or year-end date proxies. Illustrative PMU actions are examples only. Do not use this workbook as an official project status report, investment recommendation, bid model or lending assessment.

## Dashboard preview

![Logistics infrastructure MIS dashboard](dashboard-preview.png)
## Project register preview

![Project register preview](project-register-preview.png)

## Project coverage

The workbook tracks 12 selected project / programme records:

- **Dedicated Freight Corridors:** Eastern DFC and Western DFC
- **Road infrastructure:** Delhi–Mumbai Expressway and Bharatmala Pariyojana Phase-I
- **Multimodal logistics parks:** Jogighopa, Chennai (Mappedu), Bengaluru (Dabbaspete), Indore (Pithampur), Nagpur (Sindi) and Jalna Dry Port
- **Ports:** Vadhavan Port and Vizhinjam Port Phase I

The coverage is selective, not an exhaustive inventory of all Indian logistics infrastructure projects.

## What's inside the workbook

| Sheet | Purpose |
|---|---|
| `Dashboard` | KPI summary, programme filter, project watchlist, top risks, risk heat map, action status and charts |
| `Project_Register` | Master project register with baseline/latest cost fields, progress, dates, delay, status, RAG, confidence and source IDs |
| `Milestones` | 36 event and delivery milestones with baseline, forecast, actual date, variance and automatic flags |
| `Risk_Register` | 14 risks scored using likelihood × impact, with mitigation, owner, status and source references |
| `Action_Tracker` | 10 illustrative PMU follow-up actions, owners, due dates and overdue flags |
| `Settings` | Report date, RAG thresholds and dropdown lists |
| `Sources` | 63 source records, including public URLs referenced by source IDs in the registers |
| `README` | In-workbook guide, update instructions and methodology notes |

## MIS logic

### Project RAG status

The dashboard applies editable thresholds from the `Settings` sheet:

- **Red:** a documented critical issue is flagged, or delay is greater than 12 months, or cost variance is greater than 25%.
- **Amber:** delay is at least 1 month, or cost variance is greater than 10%, where the project is not Red.
- **Green:** no Red or Amber trigger is present.
- **Closed:** the project is marked completed.

The model calculates delay in months from the original target date to the actual completion date for completed projects, or to the later of the current report date and latest forecast for ongoing projects. The month conversion uses 30.4375 days per month.

### Risk scoring

Risk score = **Likelihood × Impact**, with each input scored from 1 to 5.

- High: 15–25
- Medium: 8–14
- Low: 1–7

Closed risks are excluded from the dashboard's open-risk view.

## Data quality and interpretation notes

- **Latest-cost blanks are intentional.** Where a current public cost could not be compared with the original award / sanctioned basis, the latest-cost cell is left blank rather than assuming zero cost overrun.
- **Bharatmala:** the ₹5.35 lakh crore approved scheme outlay is not compared against a separate awarded-work capital-cost figure because the two measures do not share a like-for-like basis. The workbook uses the latest official progress figure located for March 2026: 26,425 km awarded and 22,590 km constructed.
- **Dedicated Freight Corridors:** the combined official DFC cost is ₹1,24,005 crore. The EDFC ₹51,000 crore split is secondary-reported and the WDFC ₹73,005 crore split is derived by subtraction; neither is presented as an independently published corridor-level actual. EDFC scope was also curtailed from the original Dankuni endpoint to Sonnagar.
- **Cost roll-ups are directional.** The dashboard sums only selected rows with a published / approved latest cost. It is not a consolidated portfolio valuation, and scope changes mean not every comparison is fully like-for-like.
- **Delhi–Mumbai Expressway:** the ₹1 lakh crore cost is an approximate official description. The 78% progress figure is the midpoint of a reported 75–80% range; the remaining-package forecast is identified in the workbook as provisional secondary reporting.
- **Jogighopa:** a public source lists the MMLP terminal among completed inland-waterway works. This is not treated as proof that the full logistics park has reached commercial operations.
- **Nagpur / Sindi:** first-rake operations and the November 2026 bhoomipujan are treated as separate from full Phase-I completion. The revised full-build-out baseline and current cost remain unconfirmed in the cited public update.
- **Vadhavan:** the latest official Phase-I operational indication is “by 2030”. The workbook uses 31 December 2030 as a year-end proxy because an exact day was not published.
- **Confidence labels** reflect source quality and recency, not a statistically calculated probability.

Always read the `Key issue / latest update`, `Data confidence` and `Sources` columns before quoting an individual project figure.

## Updating the workbook

1. Change the report date in `Settings!B5`.
2. Update blue input cells in `Project_Register` (latest cost only when a comparable published / approved figure exists, forecast, actual completion, progress, completion flag, critical-issue flag, update note and source IDs).
3. Update `Milestones`, `Risk_Register` and `Action_Tracker` using dated public evidence.
4. Do not overwrite black formula cells. The dashboard and RAG flags recalculate from the input sheets.
5. Add new source records in `Sources` and cite their IDs in the relevant register row.

## Selected public references

The workbook's `Sources` sheet contains the full source register. Selected official references include:

- [MoRTH / PIB – Highways Transformation and Bharatmala progress (14 June 2026)](https://www.pib.gov.in/PressReleasePage.aspx?PRID=2272639)
- [MoRTH / PIB – Multi Modal Logistics Parks (2 April 2025)](https://www.pib.gov.in/PressReleasePage.aspx?PRID=2117707)
- [MoRTH / PIB – Sindi MMLP update (1 November 2026)](https://www.pib.gov.in/PressReleasePage.aspx?PRID=2331235)
- [PIB – Vadhavan Port connectivity and Phase-I target (3 April 2026)](https://www.pib.gov.in/PressReleasePage.aspx?PRID=2248915)
- [PIB – Vizhinjam Phase-I operations and expansion (13 February 2026)](https://www.pib.gov.in/PressReleasePage.aspx?PRID=2227667)
- [CAG – Report No. 22 of 2021, Railways / Dedicated Freight Corridors](https://cag.gov.in/uploads/download_audit_report/2021/22%20of%202021-0624d80426ef498.58288689.pdf)

## Repository contents

- `Logistics_Infra_Project_Tracker.xlsx` — working Excel MIS dashboard and supporting registers
- `dashboard-preview.png` — dashboard screenshot
- `project-register-preview.png` — project-register screenshot

## Tools

Microsoft Excel workbook with formula-driven KPI, status, schedule, cost-variance, risk and action logic. No macros are required.
