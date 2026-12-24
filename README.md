# Hotel Cancellation Analysis (Excel Project)

## Introduction

Every summer, hotels face the challenge of managing cancellations during periods of high demand and premium room pricing. For this resort, cancellations put approximately **$1 million in potential revenue at risk during a single summer**.

This project analyzes hotel booking data across three summer periods to understand:

- Why July and August are particularly important for revenue management
- Which customers are most likely to cancel
- How booking behavior impacts revenue
- What strategy the resort can adopt to reduce losses during peak season

The entire analysis was completed in **Microsoft Excel**, covering data cleaning, exploration, KPI analysis, and dashboard creation.

---

## Table of Contents

- [Introduction](#introduction)
- [Project Objectives](#project-objectives)
- [Dataset Overview](#dataset-overview)
- [Tools Used](#tools-used)
- [Key Findings](#key-findings)
- [Business Recommendation](#business-recommendation)
- [Dashboard Preview](#dashboard-preview)
- [Conclusion](#conclusion)
- [Skills Demonstrated](#skills-demonstrated)
- [Author](#author)

---

## Project Objectives

This analysis was designed to answer four key business questions:

1. When do cancellation rates spike and by how much?
2. How much potential revenue is at risk because of cancellations?
3. Do early bookers cancel more often than last-minute bookers?
4. What strategy can reduce revenue loss during peak summer months?

---

## Dataset Overview

The dataset contains **119,390 hotel booking records** covering July 2015 to August 2017.

This analysis focuses on **40,060 resort hotel booking records** across three summer periods.

### Key Dataset Columns

| Column | Description |
|---|---|
| Hotel | Property type where the booking was made |
| Arrival Date | Scheduled guest arrival date, constructed from the arrival year, month, and day |
| Lead Time | Number of days between booking and arrival |
| Distribution Channel | Booking platform or booking method |
| Customer Type | Category of customer |
| Country | Guest country of origin |
| Deposit Type | Type of deposit associated with the booking |
| Average Daily Rate | Average daily room rate associated with the reservation |
| Status | Reservation status, including Check-Out, Canceled, and No-Show |
| Status Update | Date the reservation status was last updated |
| Cancelled | Binary indicator (1 = cancelled, 0 = not cancelled) |

### Calculated Fields

| Column | Description |
|---|---|
| Booking Date | Calculated from arrival date and lead time |
| Nights | Total weekday and weekend nights booked |
| Guests | Total number of adults, children, and babies included in the reservation |
| Revenue | Estimated booking revenue from completed stays |
| Revenue Loss | Potential booking revenue at risk from cancellations |

---

## Tools Used

- Microsoft Excel
  - Data Cleaning
  - Pivot Tables
  - Pivot Charts
  - KPI Analysis
  - Dashboard Design
  - Conditional Formatting
  - Trend Analysis

---

## Key Findings

### 1. Summer Cancellation Rates Increased for Three Consecutive Years

Analysis of cancellation trends across all three summer periods revealed a growing revenue management challenge.

| Year | July Cancellation Rate | August Cancellation Rate | Combined Summer Cancellation Rate |
|---|---:|---:|---:|
| 2015 | 23.2% | 26.0% | 24.6% |
| 2016 | 31.6% | 34.3% | 33.1% |
| 2017 | 37.6% | 38.5% | 38.1% |

- Summer cancellation rates increased from **24.6% in 2015 to 33.1% in 2016 and 38.1% in 2017**.
- August 2017 recorded the highest monthly cancellation rate in the dataset at approximately **39%**.
- The combined summer cancellation rate increased by **13.5 percentage points** between 2015 and 2017.

At the same time, the **Average Daily Rate (ADR)** also increased during these months.

| Year | July ADR | August ADR |
|---|---:|---:|
| 2015 | $126.26 | $155.55 |
| 2016 | $155.46 | $190.96 |
| 2017 | $177.68 | $207.35 |

August ADR increased from **$155.55 in 2015 to $207.35 in 2017**.

This meant the resort faced increasing cancellation exposure during periods of premium room pricing.

---

### 2. Summer Cancellations Put Nearly $1 Million in Revenue at Risk

The potential financial impact was substantial.

#### Revenue at Risk in Summer 2016

| Month | Cancelled Bookings and No-Shows | Potential Revenue at Risk |
|---|---:|---:|
| July | 456 | $398,143 |
| August | 578 | $593,037 |
| **Total** | **1,034** | **$991,181** |

Potential revenue at risk was calculated using the Average Daily Rate and the total number of nights associated with cancelled reservations and no-shows, excluding non-refundable bookings from the revenue calculation.

Combined, cancellations exposed the resort to nearly:

### $1 Million in Potential Revenue Loss

These cancellations occurred during a period of premium room pricing, creating a significant opportunity for revenue recovery through improved reservation and inventory management.

---

### 3. Early Bookers Cancel More and Pay Less

Segmenting bookings by lead time for July and August 2016 revealed two distinct customer behaviors.

| Booking Type | Cancellation Rate | Average Daily Rate |
|---|---:|---:|
| More than 30 days in advance | 38% | $169 |
| Within 30 days of arrival | 20% | $191 |

#### Key Insight

Guests who booked within 30 days of arrival:

- Cancelled less frequently.
- Booked rooms at higher average nightly rates.

Meanwhile, guests booking more than 30 days in advance:

- Cancelled at much higher rates.
- Booked rooms at lower average nightly rates.

Bookings made within 30 days of arrival recorded approximately **46.3% lower relative cancellation risk** and **13.1% higher average daily rates**.

This presents an opportunity to improve room allocation and recover potential revenue through shorter-lead-time reservations.

---

### 4. Bookings Made Within 30 Days of Arrival Accounted for Only 17% of Summer Cancellations

Another important finding was that bookings made within 30 days of arrival accounted for only:

### 17% of Total Summer Cancellations

Of the 1,034 cancellations and no-shows recorded during July and August 2016, only 175 were associated with bookings made within 30 days of arrival.

The remaining 859 originated from reservations made more than 30 days in advance.

| Booking Type | Total Bookings | Cancellations and No-Shows | Share of Total Cancellations |
|---|---:|---:|---:|
| More than 30 days in advance | 2,266 | 859 | 83.1% |
| Within 30 days of arrival | 860 | 175 | 16.9% |
| **Total** | **3,126** | **1,034** | **100%** |

The combination of lower cancellation rates and higher average daily rates makes shorter-lead-time bookings an important consideration in the resort's revenue management strategy.

---

### 5. Early Cancellations Create Opportunities for Revenue Recovery

Among the 853 explicit cancellations associated with reservations made more than 30 days in advance, 665 were cancelled more than 30 days before arrival.

| Cancellation Timing | Cancelled Reservations |
|---|---:|
| More than 30 days before arrival | 665 |
| Within 30 days of arrival or later | 188 |
| **Total** | **853** |

This represents approximately **78% of advance-booking cancellations**, providing the resort with opportunities to resell available rooms before the final 30-day booking window.

Given the higher average daily rates associated with shorter-lead-time bookings, effectively managing this window could improve revenue recovery and room utilization.

---

## Business Recommendation

### Implement a Controlled Overbooking and Revenue Recovery Strategy for July and August

Based on the findings, the recommended strategy is to prioritize reselling cancelled reservations to customers booking within 30 days of arrival and introduce controlled overbooking based on historical cancellation patterns, expected occupancy, and available room capacity.

### Why This Works

- Guests booking within 30 days of arrival are less likely to cancel.
- Shorter-lead-time bookings carry higher average daily rates.
- Advance bookings carry considerably higher cancellation risk.
- A significant proportion of advance-booking cancellations occur early enough to provide opportunities for resale.

### Recommended Actions

#### 1. Recover Cancelled Inventory

- Immediately release cancelled reservations for resale.
- Prioritize shorter-lead-time bookings during peak summer months.
- Review room pricing based on remaining availability and demand.

#### 2. Introduce Controlled Overbooking

- Estimate expected cancellations using historical booking patterns.
- Establish overbooking limits based on daily room capacity and expected occupancy.
- Monitor guest relocation risks and associated costs.

#### 3. Monitor Commercial Performance

Track the following performance indicators to evaluate the effectiveness of the strategy:

- Cancellation Rate
- Occupancy Rate
- Average Daily Rate (ADR)
- Revenue per Available Room (RevPAR)
- Revenue Recovered from Cancelled Bookings

### Expected Benefits

- Higher occupancy rates
- Reduced revenue loss from cancellations
- Better room utilization
- Increased revenue per available room
- Improved revenue forecasting
- Better management of cancellation and overbooking risks

The goal is to implement a **data-informed revenue optimization strategy** built around observed customer behavior, historical cancellation patterns, and available room capacity.

---

## Dashboard Preview

![Dashboard Screenshot](images/1755254337334.jpg)

---

## Conclusion

Three summer periods of resort booking data revealed a clear and actionable story:

- Summer cancellation rates increased from **24.6% in 2015 to 38.1% in 2017**.
- Nearly **$1 million in potential revenue** was exposed to cancellations during July and August 2016.
- Advance bookings carried a considerably higher cancellation risk.
- Bookings made within 30 days of arrival recorded lower cancellation rates and higher average daily rates.
- Early cancellations created opportunities to resell rooms and recover potential revenue.

By combining proactive inventory recovery, shorter-lead-time booking strategies, and controlled overbooking, the resort has an opportunity to improve occupancy, strengthen revenue management, and reduce its exposure to summer cancellations.

This project demonstrates how Excel can be used not just for reporting, but for practical business analytics and strategic decision-making.

---

## Skills Demonstrated

- Data Cleaning in Excel
- Exploratory Data Analysis (EDA)
- Revenue Analysis
- Customer Segmentation
- Trend Analysis
- KPI Dashboard Design
- Business Problem Solving
- Data Visualization
- Data-Driven Recommendation Development

---

## Author

**Muh'Qoozim Muh'Jamiu**  
Data Analyst | Excel | SQL | Power BI | Python

- [Portfolio](https://giftedjamiu.vercel.app)
- [GitHub](https://github.com/Giftedman1)
- [Medium](https://medium.com/@qoozimjamiu21)
- [Email](mailto:qoozimjamiu21@gmail.com)
