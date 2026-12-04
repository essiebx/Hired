# Hired : Candidate Funnel & Recruitment Conversion Diagnostics
### SQL | PostgreSQL | Python | dbt | Power BI | Analytics Engineering

## 1. Project Overview

An end-to-end People Analytics and Analytics Engineering project designed to investigate recruitment funnel performance, candidate progression, hiring efficiency, and operational bottlenecks.

The project simulates an Applicant Tracking System (ATS) analytics environment, transforming recruitment lifecycle data into reliable, actionable insights for Talent Acquisition teams and HR leadership.

Rather than focusing solely on funnel visualization, the project explores how recruitment data can be ingested, modeled, validated, analyzed, and transformed into operational intelligence.

**Project Type:** Analytics Engineering / People Analytics / Business Intelligence  
**Domain:** Human Resources / Talent Acquisition  
**Status:** In Development  
**Data:** Synthetic recruitment data  
**Primary Audience:** Talent Acquisition Managers, HR Business Partners, Recruitment Operations, People Analytics Teams

---

## 2. Business Problem

Recruitment teams often face challenges understanding where candidates disengage, which hiring stages create bottlenecks, how recruitment sources contribute to successful hires, and why qualified candidates fail to progress through the hiring process.

Although Applicant Tracking Systems capture recruitment activity, raw operational data is often fragmented across applications, interviews, assessments, recruiters, and offers.

This project addresses the following business questions:

- Where are the largest candidate drop-offs occurring?
- Which recruitment stages contribute most to hiring delays?
- Which sourcing channels generate candidates who successfully progress through the hiring process?
- How does recruitment efficiency vary across departments and job roles?
- What proportion of extended offers are accepted?
- Which recruitment processes require operational improvement?
- How reliable and complete is the underlying recruitment data?

## 3. Business Objectives

1. Build a reproducible recruitment analytics pipeline.
2. Develop a relational data model representing candidate applications and recruitment events.
3. Establish standardized recruitment KPIs and business definitions.
4. Identify candidate progression patterns and recruitment bottlenecks.
5. Evaluate recruitment source performance and offer acceptance.
6. Develop an interactive dashboard for operational and strategic decision-making.
7. Implement automated data validation and transformation testing.
8. Demonstrate production-oriented analytics engineering practices.

---

## 4. Scope

### In Scope

- Recruitment funnel conversion analysis
- Candidate stage progression
- Recruitment source effectiveness
- Stage aging and time-to-hire
- Offer acceptance analysis
- Recruiter and requisition workload diagnostics
- Data quality and pipeline validation
- SQL analytics and BI visualization
- Automated ingestion and transformation

### Out of Scope

- Automated candidate ranking
- AI-driven hiring decisions
- Predictive rejection or hiring models
- Individual candidate suitability scoring
- Production integrations with confidential employer ATS systems

The project is intended for process analytics and operational improvement, not automated employment decision-making.

---

## 5. Data Strategy

The project will use a synthetic ATS dataset or publicly available recruitment data where licensing permits.

Synthetic data will be designed to represent realistic recruitment workflows, including:

- Multiple departments and job requisitions
- Multiple recruitment sources
- Candidate applications
- Stage transitions and timestamps
- Interview and assessment outcomes
- Candidate withdrawals
- Rejections
- Offers and offer decisions
- Recruiter assignments

Synthetic data will be clearly identified as simulated. Analytical findings will not be presented as evidence of actual labor-market or employer behavior.

### Proposed Data Volume

| Entity | Target Volume |
|---|---:|
| Candidates | 8,000 |
| Job Requisitions | 150 |
| Applications | 12,000 |
| Recruitment Stage Events | 45,000–70,000 |
| Interviews | 18,000 |
| Offers | 2,000–3,000 |

Volumes may be adjusted to match the source dataset and ensure coherent relationships.

---

## 6. Data Model

### candidates

| Column | Description |
|---|---|
| candidate_id | Unique candidate identifier |
| created_at | Candidate record creation timestamp |
| location_region | Broad geographic region |
| consent_status | Simulated consent/processing status |

### jobs

| Column | Description |
|---|---|
| job_id | Unique requisition identifier |
| job_title | Position title |
| department | Hiring department |
| job_level | Junior, Mid, Senior, Lead |
| location_type | Remote, Hybrid, Onsite |
| opened_at | Requisition opening timestamp |
| closed_at | Requisition closure timestamp |
| recruiter_id | Assigned recruiter |

### applications

| Column | Description |
|---|---|
| application_id | Unique application identifier |
| candidate_id | Candidate reference |
| job_id | Requisition reference |
| source_id | Recruitment source reference |
| applied_at | Application timestamp |
| current_status | Current application status |

### stage_events

| Column | Description |
|---|---|
| event_id | Unique event identifier |
| application_id | Application reference |
| stage | Recruitment stage |
| event_type | Entered, Passed, Failed, Withdrawn, Skipped |
| event_timestamp | Event occurrence timestamp |
| rejection_reason | Standardized reason where applicable |

### interviews

| Column | Description |
|---|---|
| interview_id | Unique interview identifier |
| application_id | Application reference |
| interview_type | Technical, Behavioral, Case, Panel |
| scheduled_at | Interview scheduling timestamp |
| completed_at | Interview completion timestamp |
| outcome | Pass, Fail, Pending, Cancelled |

### offers

| Column | Description |
|---|---|
| offer_id | Unique offer identifier |
| application_id | Application reference |
| offered_at | Offer extension timestamp |
| decision | Accepted, Declined, Withdrawn, Pending |
| decision_at | Decision timestamp |
| salary_band | Simulated salary band |

### recruitment_sources

| Column | Description |
|---|---|
| source_id | Unique source identifier |
| source_name | Referral, Job Board, Careers Page, LinkedIn, Agency |
| source_category | Internal, Organic, Paid, Referral, Agency |

### recruiters

| Column | Description |
|---|---|
| recruiter_id | Unique recruiter identifier |
| recruiter_name | Synthetic recruiter name |
| department | Recruitment team |

---

## 7. Analytics Questions

### Funnel Performance

1. How many unique applications entered each recruitment stage?
2. What percentage of applicants progressed between consecutive stages?
3. Which stages have the highest candidate attrition?
4. What percentage of applications resulted in an accepted offer?
5. How does funnel conversion vary across departments?

### Recruitment Operations

6. What is the median time spent in each recruitment stage?
7. Which stages have the highest average and median waiting times?
8. Which open applications have exceeded defined stage-aging thresholds?
9. How does time-to-hire differ by job level?
10. Which requisitions have the longest recruitment cycles?

### Source Effectiveness

11. Which sourcing channels generate the most applications?
12. Which sources produce the highest offer acceptance rates?
13. Which sources have the highest application-to-hire conversion?
14. Are high-volume sources necessarily high-quality sources?

### Offer Analytics

15. What is the offer acceptance rate?
16. How does acceptance vary by department and job level?
17. What are the most frequently recorded offer-decline reasons?
18. How long do candidates take to respond to offers?

### Data Quality

19. Are there duplicate applications or invalid candidate references?
20. Are recruitment events missing timestamps?
21. Are stage transitions logically inconsistent?
22. Are offers linked to applications that never reached the offer stage?

---

## 8. KPI Framework

| KPI | Definition |
|---|---|
| Applications Received | Count of distinct applications |
| Stage Conversion Rate | Applications progressing to next stage / eligible applications entering current stage |
| Stage Drop-off Rate | Applications exiting a stage without progressing / eligible applications entering stage |
| Application-to-Hire Conversion | Applications resulting in accepted offers / eligible application cohort |
| Offer Acceptance Rate | Accepted offers / decided offers |
| Time-to-Hire | Median elapsed time from application to offer acceptance |
| Time-to-Fill | Elapsed time from requisition opening to position being filled |
| Stage Aging | Elapsed time since entry into current stage for active applications |
| Source Conversion | Accepted hires / applications attributed to a source |
| Interview Pass Rate | Candidates passing an interview / candidates with completed interview outcomes |
| Requisition Aging | Elapsed time since requisition opening for open positions |
| Pipeline Completeness | Percentage of records satisfying required field and relationship constraints |

All KPIs will have documented numerator, denominator, grain, exclusions, and reporting period.

---

## 9. Technical Architecture

```text
Synthetic ATS Dataset / Public Dataset
                |
                v
        Python Ingestion
                |
                v
       Raw PostgreSQL Layer
                |
                v
       dbt Staging Models
                |
                v
     Intermediate Transformations
                |
                v
        Analytics Marts
                |
                v
         Power BI Dashboard
```

### Technology Stack

| Technology | Role |
|---|---|
| Python | Ingestion, cleaning, validation |
| PostgreSQL | Relational data storage |
| SQL | Analytical queries and KPI calculations |
| dbt | Transformation, documentation, testing |
| Power BI | Interactive reporting |
| pytest | Python pipeline tests |
| Docker | Reproducible development environment |
| GitHub Actions | CI and automated testing |
| Prefect | Optional workflow orchestration |

---

## 10. Dashboard Wireframe

### Page 1: Recruitment Overview

- Total applications
- Active requisitions
- Accepted offers
- Application-to-hire conversion
- Median time-to-hire
- Offer acceptance rate
- Recruitment funnel visualization
- Recruitment trend over time

### Page 2: Funnel Diagnostics

- Stage-wise candidate counts
- Conversion rates
- Drop-off rates
- Department comparisons
- Job-level comparisons
- Cohort conversion trends

### Page 3: Recruitment Operations

- Median stage duration
- Stage aging distribution
- Open application backlog
- Requisition aging
- Recruiter workload
- Bottleneck identification

### Page 4: Source Effectiveness

- Applications by source
- Progression by source
- Accepted hires by source
- Offer acceptance by source
- Application-to-hire conversion by source

### Page 5: Data Quality

- Missing timestamps
- Invalid stage transitions
- Duplicate applications
- Referential integrity failures
- Unresolved application outcomes
- Pipeline execution status

---

## 11. Data Quality & Testing

### Database Tests

- Primary key uniqueness
- Foreign key integrity
- Required field completeness
- Valid recruitment stage values
- Valid event ordering
- Valid offer/application relationships

### dbt Tests

- Unique and not-null constraints
- Referential integrity
- Accepted values
- Custom business-rule tests
- KPI consistency checks

### Python Tests

- Schema validation
- Duplicate detection
- Timestamp parsing
- Null handling
- Idempotent ingestion
- Error handling
- Incremental load validation

---

## 12. Production-Oriented Features

The project will progressively implement:

- Incremental ingestion
- Idempotent database loads
- Structured logging
- Pipeline execution tracking
- Data quality monitoring
- Retry and failure handling
- Environment-based configuration
- Docker-based setup
- Automated CI checks
- Documentation generation
- Scheduled refreshes

Production readiness will be demonstrated through reproducibility, automated checks, operational monitoring and clear limitations, rather than simply deploying a dashboard.

---

## 13. Repository Structure

```text
candidate-funnel-analytics/
│
├── data/
│   ├── raw/
│   └── synthetic/
│
├── ingestion/
│   ├── extract.py
│   ├── validate.py
│   └── load.py
│
├── sql/
│   ├── schema.sql
│   └── analysis/
│
├── dbt/
│   ├── models/
│   │   ├── staging/
│   │   ├── intermediate/
│   │   └── marts/
│   ├── tests/
│   └── dbt_project.yml
│
├── dashboard/
│   └── recruitment_analytics.pbix
│
├── tests/
│   └── test_pipeline.py
│
├── docs/
│   ├── data_dictionary.md
│   ├── metric_definitions.md
│   └── architecture.md
│
├── docker-compose.yml
├── requirements.txt
├── .env.example
├── README.md
└── LICENSE
```

---

## 14. Deliverables

1. Reproducible synthetic ATS dataset.
2. PostgreSQL relational schema.
3. Python ingestion and validation pipeline.
4. SQL recruitment analytics queries.
5. dbt staging and analytical models.
6. Data quality tests.
7. Interactive Power BI dashboard.
8. Data dictionary and KPI documentation.
9. Architecture and data lineage diagrams.
10. Docker-based local deployment.
11. CI workflow and testing evidence.
12. Business insights and recommendations report.
13. GitHub repository with setup instructions.

---

## 15. Success Criteria

The project will be considered complete when:

- A new user can reproduce the environment from documented instructions.
- Data can be loaded repeatedly without duplicate records.
- Core transformations execute successfully.
- Automated data quality tests pass.
- Recruitment KPIs reconcile with underlying SQL records.
- Dashboard metrics refresh from the database.
- Analytical findings are supported by reproducible queries.
- Limitations of synthetic data are clearly documented.
- The project demonstrates a complete data lifecycle from source to insight.

---

## 16. Portfolio Positioning

This project demonstrates practical experience in:

- SQL-based business analytics
- Relational and event-based data modeling
- Analytics engineering
- Data ingestion and transformation
- Data quality assurance
- Business intelligence
- Recruitment operations analytics
- Metric definition and governance
- Reproducible analytical workflows

It complements a marketing funnel analytics project by applying funnel methodology to a distinct operational domain while introducing deeper data engineering, temporal analysis, and process diagnostics.

---

## 17. Future Enhancements

- Simulated ATS API integration
- Near-real-time recruitment event ingestion
- Advanced cohort and survival analysis
- Recruitment capacity planning
- Privacy-aware workforce analytics
- Automated anomaly detection for recruitment process metrics
- Semantic metrics layer
- Interactive analytics application

**Disclaimer:** This project uses synthetic or appropriately licensed public data. Results are illustrative and should not be interpreted as actual employer recruitment performance or used to make employment decisions.
