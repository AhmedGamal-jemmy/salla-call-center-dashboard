# Salla Call Center Dashboard — Power BI

A (dynamic) operations dashboard for a call center, built in Power BI on real company data from Salla (Saudi Arabia). The source data arrived as CSV files; the report is built on a related data model with DAX measures rather than a single flat table.


## What it answers

- How many calls were handled, and what share were abandoned or answered
- How service level compares with the 85% target
- Which projects lose the most calls to abandonment
- How each agent performs on call volume, average speed of answer and service level

## Overview

Handled calls, total calls, abandon rate, answer rate and average ASA, with call volume by month, outcome distribution and service level against target.

![Overview](images/overview.png)

## Agent Performance

Calls handled and calls offered per agent, average ASA by agent, calls handled within threshold by gender, and a service-level rating per agent and project.

![Agent Performance](images/agent-performance.png)

## Monthly trend

![Handled calls by month](images/handled-calls-by-month.png)

![Abandoned calls by month](images/abandon-calls-by-month.png)

![Answer time by month](images/answer-time-by-month.png)

## Built with

- **Power BI Desktop** — data modelling, DAX measures, report design
- **CSV** — source data
- Custom report theme, icons and layout

## Data model and DAX

- CSV files related into a model with a date table for month-level analysis
- DAX measures for handled calls, abandon rate, answer rate, average ASA and service level against a target
- Project, agent and month slicers that filter every page from the model
- Agent-level rating logic that classifies each agent's service level as Excellent or Good

## Data cleaning

The source data went through a cleaning step before modelling, so the measures are built on consistent names, types and categories.

## Files

- `images/` — the five dashboard pages
- `salla-call-center-dashboard.pdf` — full export
