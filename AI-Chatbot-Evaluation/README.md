# AI Chatbot vs. Human Agent: Customer Service Performance Analysis

**Tableau · KPI Analysis · Interactive Dashboards · Calculated Fields · Table Calculations · Parameter-Driven Analysis · Opportunity Matrix · What-if Analysis**

## Project overview

A customer service team needs to evaluate whether AI chatbots can reduce operating costs and response times while maintaining service quality and customer satisfaction. This Tableau project uses 10,000 simulated customer service interactions sourced from Kaggle, covering six query types from January to June 2024, to assess AI performance against human agents and identify opportunities for further AI adoption.

- **Operational efficiency** — Compare AI and human agents across response time, interaction cost, cost per resolution and resolution rate.
- **Customer experience** — Examine how customer satisfaction, sentiment and follow-up requirements vary by service provider and resolution status.
- **Performance trends** — Track monthly changes in key performance indicators and identify differences across six customer query types.
- **AI adoption opportunities** — Identify which query types offer the strongest balance between cost savings and service quality, and prioritise areas for AI expansion or improvement.
- **Scenario analysis** — Estimate how improvements in AI resolution rates could affect the number of successfully resolved interactions and the average cost per resolution.

## Analysis approach

I developed five analytical worksheets and two interactive Tableau dashboards using calculated fields, conditional aggregation, table calculations, dynamic parameters, global filters and highlight actions. I built a four-quadrant opportunity matrix using overall cost savings and resolution rate gaps as performance benchmarks to assess AI adoption priorities.

I also developed a parameter-driven what-if model to simulate AI resolution rate improvements of up to 10 percentage points and quantify potential operational benefits under constant interaction volume and service cost assumptions.

## Transferable applications

The analytical approach can be adapted to other business scenarios and industries involving automation, operational efficiency and resource allocation.

- **Banking and financial services** — Evaluate automated customer support and transaction enquiry handling.
- **E-commerce and retail** — Assess chatbot performance in order tracking, returns and product enquiries.
- **Telecommunications** — Identify technical support processes suitable for further automation.
- **Logistics and transportation** — Evaluate automated shipment tracking and customer enquiry resolution.
- **Shared services and business process outsourcing (BPO)** — Compare automated and human service delivery costs, productivity and service quality.

[Executive overview ↗](https://public.tableau.com/app/profile/bluce.li8807/viz/AIvshumanserviceperformance-update-12_16Final/ExecutivePerformanceOverview) · [Operational insights ↗](https://public.tableau.com/views/AIvshumanserviceperformance-update-12_16Final/OperationalInsightsOptimisation?:showVizHome=no) · [Download the Tableau workbook](Project.twbx)

## Executive overview

Across all six query types combined, the chatbot cost **52% less per resolved issue**, but its resolution rate trailed human agents by **8.4 percentage points**.

| Full dataset | AI chatbot | Human agents |
|---|---:|---:|
| Interactions | 4,951 | 5,049 |
| Average response time | 1.51 min | 7.05 min |
| Cost per interaction | $3.01 | $7.00 |
| Cost per resolution | $4.26 | $8.86 |
| Resolution rate | 70.57% | 78.97% |
| Satisfaction out of 5 | 3.31 | 3.26 |
| Average sentiment score | 0.299 | 0.400 |
| Follow-up required | 19.27% | 19.35% |

Human agents recorded higher average sentiment scores, while follow-up rates were nearly identical. Average satisfaction differed by just 0.05 points between handlers. The difference by outcome was larger. Customers rated resolved chatbot interactions **3.69/5** versus **2.19/5** for pending ones. Human agents showed the same pattern, at **3.47** versus **2.14**.

[![Executive overview with KPI comparisons, monthly satisfaction and outcomes by handler](https://public.tableau.com/views/AIvshumanserviceperformance-update-12_16Final/ExecutivePerformanceOverview.png?:showVizHome=no)](https://public.tableau.com/app/profile/bluce.li8807/viz/AIvshumanserviceperformance-update-12_16Final/ExecutivePerformanceOverview)

## Operational insights and recommendations

The opportunity matrix compares each query type with two overall benchmarks. A promising pilot combines cost savings of at least 51.9% with a resolution gap of no more than 8.4 percentage points (pp).

- **Pilot billing questions, account updates and technical support.** All three beat both full-dataset benchmarks. Billing questions had the largest cost advantage (54.5%). Account updates had the smallest resolution gap (5.77 pp).
- **Improve product information coverage.** The resolution gap was 8.72 pp. Review unresolved questions and test revised answers before expanding.
- **Keep human assistance available for password resets and shipping enquiries.** Review escalations first. Password resets had the largest resolution gap (12.94 pp) despite a 48.66% cost advantage.

[![Query-level comparison and AI opportunity matrix with three pilot candidates in the lower-right quadrant](https://public.tableau.com/views/AIvshumanserviceperformance-update-12_16Final/OperationalInsightsOptimisation.png?:showVizHome=no)](https://public.tableau.com/views/AIvshumanserviceperformance-update-12_16Final/OperationalInsightsOptimisation?:showVizHome=no)

**Try the scenario.** Select Password Reset, set the improvement slider to 5 pp and hover over the bubble. At the same AI volume (796 interactions) and total AI cost, the model estimates about **40 extra resolutions** and a drop from **$4.51 to $4.20** per resolution. The slider changes the tooltip estimates. The matrix retains observed values.

## Metric definitions and limitations

I checked 10,000 unique interaction IDs and found no missing values. The sample covers 1 January through 28 June 2024, so June is partial.

- **Cost per resolution** divides all interaction costs, including unresolved cases, by the number of distinct resolved interactions for each handler.
- **The matrix** plots the relative reduction in cost per resolution against the human resolution rate minus the AI rate. Bubble size represents both handlers’ combined volume. The fixed lines at 51.9% and 8.4 pp are rounded full-sample benchmarks.
- **The scenario** caps resolution at 100% and excludes implementation costs. Case complexity may differ by handler. Validate the simulated findings in a controlled pilot and monitor resolution, satisfaction and follow-up rates.

## Files and source

Open [Project.twbx](Project.twbx) in Tableau to explore the packaged extract. [Source_Data.zip](Source_Data.zip) contains the original CSV and its [CDLA-Sharing-1.0 licence](https://cdla.dev/sharing-1-0/).

Data from *Customer Service Interactions for AI Chatbot Evaluation*, a simulated Kaggle dataset. Analysis and dashboards by Bluce Li.
