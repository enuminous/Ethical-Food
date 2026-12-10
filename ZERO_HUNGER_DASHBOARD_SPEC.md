# ZERO HUNGER — Public Dashboard Specification

**Status:** Product specification / no live data connection  
**Version:** 0.1.0 · 2026-12-10

## 1. Purpose

Communicate regional food-security conditions, program delivery, costs, and outcomes without exposing identifiable people or implying greater certainty than the data supports. This is a reporting interface, not an eligibility engine or surveillance system.

## 2. Audience and access

- **Public:** aggregate indicators, definitions, methodology, dates, limitations, funding, and assurance findings.
- **Community:** local service information, schedules, accessible feedback and grievance routes, and plain-language results.
- **Operational:** role-restricted inventory, procurement, delivery, incident, and reconciliation records.
- **Assurance:** controlled access to source evidence under privacy and security controls.

Never expose beneficiary names, precise household locations, case details, sensitive health information, or small-cell data that could identify people.

## 3. Dashboard sections

1. Food-security context: dated indicators from identified official or qualified sources, with population, geography, definition, and period.
2. Access and coverage: unique people and households reached, service frequency, geographic reach, and known gaps.
3. Affordability and markets: defined local basket prices, market availability, price change, and collection method.
4. Nutrition: approved population-level indicators with qualified interpretation and privacy safeguards.
5. Production and livelihoods: producer participation, procurement, payment timeliness, and documented livelihood indicators.
6. Logistics: stock availability, delivery timeliness, loss, storage utilization, and contingency readiness.
7. Finance: budget, commitments, expenditure, unit costs, funding source, and audit status.
8. Community accountability: feedback by category, response time, remedy status, and channels, with no identifying detail.
9. Evidence and assurance: source registry, methodology, data quality, revisions, independent findings, and unresolved issues.

## 4. Indicator metadata

Every indicator carries stable ID; exact definition and calculation; unit and denominator; geography and population; reference period and publication date; source and method; safe disaggregation; missingness and bias; uncertainty where applicable; evidence status; data owner; last update and revision history.

## 5. Evidence labels

- **OBSERVED:** directly recorded through a documented process.
- **OFFICIAL SOURCE:** published by an identified statistical or public authority.
- **ESTIMATED:** derived from incomplete observations using a stated method.
- **MODELED:** scenario output with assumptions.
- **UNRESOLVED:** insufficient or conflicting evidence.
- **SUPERSEDED:** historical value retained but replaced by a newer revision.

Do not label a value verified merely because it appears on a dashboard.

## 6. Core indicator definitions

- **Unique people reached:** deduplicated people receiving at least one defined service during the period; document deduplication and privacy method.
- **Unique households reached:** unique households receiving a defined service; state household definition.
- **Assistance timeliness:** proportion of planned assistance events delivered within the defined service window.
- **Stockout days:** days a service point could not provide a specified item or basket due to unavailability.
- **Basket cost:** observed cost of a specified local basket, with item list, quality, market sample, and date.
- **Basket affordability:** basket cost divided by the explicitly defined household resource measure.
- **Delivery loss rate:** edible quantity lost between receipt and distribution, with recovery treatment stated.
- **Producer payment days:** elapsed time between accepted delivery and payment.
- **Complaint resolution time:** elapsed time from receipt to documented remedy or reasoned closure; publish distribution, not only average.
- **Outcome change:** baseline-to-follow-up difference for a pre-specified outcome, with design and limitations.

## 7. Publication rules

Maintain source register and revision history. Flag stale data. Publish numerator and denominator where safe. Suppress small cells. Label imputation and uncertainty. Separate reported outputs from independently evaluated outcomes. Provide machine-readable aggregate data and human-readable methods. Support low bandwidth, accessibility, and offline/print alternatives.

This specification does not mean a dashboard has been implemented or connected to current data. A prototype must use clearly marked synthetic data until authorized sources and governance exist.
