

## UniHive-Africa Revenue Analysis

### Comprehensive Time Series Analysis of an EdTech Platform in Nigeria

#### 📌 Project Overview

This project presents a comprehensive time series analysis of UniHive-Africa’s revenue performance from October 2023 to October 2025. The objective is to uncover hidden revenue patterns, diagnose perceived business decline, and provide data-driven expansion and launch timing strategies for Nigerian universities.

Using academic-calendar-aware time series modeling (STL + ARIMA), the analysis reframes what initially appeared to be business failure into a predictable, sector-driven seasonal cycle, enabling confident strategic planning.

#### 🏢 Company Background
Mission

UniHive-Africa believes every individual has the potential to succeed but lacks equal opportunity. The platform exists to bridge this gap by transforming how African students reinforce classroom learning.

#### Vision

To democratize academic success across Africa by providing scalable, curriculum-aligned digital learning tools for higher education institutions.

#### 🎓 Product Description

UniHive-Africa is an EdTech platform that enables students to:

Reinforce classroom learning

Practice course-specific questions

Access assessments aligned with university curricula

Content is tailored to each institution, ensuring relevance and adoption.

#### 🚀 Current Status

Pilot Institution: Federal University Lokoja

Launch Date: October 2023

Operational Period Analyzed: October 2023 – October 2025 (25 months)

Expansion Goal: Scale across Nigerian universities and eventually Africa

### ❗ Business Challenges
1. Revenue Volatility

. Peak revenue: ₦92,700 (April 2024)

. Revenue decline to ₦9,360 (October 2025)

. Three months of near-zero sales (Oct–Dec 2024)

2. Lack of Pattern Understanding

. Management lacked clarity on:

. Whether revenue drops signaled failure

. Drivers of high vs. low performance

. Viability of the business model

3. Expansion Timing Uncertainty

. Unanswered questions:

. Best months to launch at new universities

. When to intensify marketing

. What revenue benchmarks to expect

4. Strategic Paralysis

. Consequences included:

. Poor cash-flow planning

. Investor skepticism

. Delayed market expansion

. Erosion of team confidence

#### 🎯 Project Objectives

Identify and quantify revenue patterns

Diagnose causes of volatility and decline

Determine optimal expansion timing

Generate reliable revenue forecasts

Deliver actionable strategic recommendations

Establish benchmarks for new universities

#### ✅ Success Criteria

Clear identification of seasonal cycles

Statistically validated launch windows

Forecasts supporting confident expansion

Framework for ongoing monitoring

#### 🧪 Methodology
##### Data Collection

1. Source: Paystack transaction records

2. Granularity: Monthly aggregated revenue

3. Period: October 2023 – October 2025

##### Data Preparation

1. Converted dates to pandas datetime format

2. Set monthly periods as time-series index

4. Validated integrity and missing values

5. Mapped academic calendar phases

##### 📊 Revenue Summary (Sample)
Month	Revenue (₦)	Academic Context
. Apr 2024	92,700	Peak semester
. Jun 2024	1,000	Exams
. Oct–Dec 2024	~0	Long vacation
. Mar 2025	67,600	Semester peak
. Oct 2025	9,360	Mid-semester

#### 🔍 Exploratory Data Analysis
1. Key Statistics

. Mean: ₦25,388

. Median: ₦12,400

. Std Dev: ₦29,672

. Range: ₦0 – ₦92,700

The distribution is right-skewed, indicating revenue concentration in peak months.

#### 📆 Academic Calendar Correlation

Revenue strongly correlates with Nigerian university calendars.

. Academic Phase	Avg Revenue (₦)	% of Annual
. Semester Start	47,070	45%
. Early Semester	39,400	19%
. Mid-Semester	10,120	5%
. Exams	2,200	1%
. Vacation	~1,700	3%

Correlation coefficient: r = 0.81

#### 🔎 Time Series Decomposition (STL)
Components

. Trend: Growth → stabilization → slight decline

. Seasonality: Explains 68% of revenue variance

. Residuals: Small and random

#### Interpretation

Revenue variation is systematic, not random—confirming predictability.

##### 🧠 Stationarity Testing

. Test: Augmented Dickey-Fuller

. Result: Stationary after seasonal adjustment

Implication: Suitable for ARIMA modeling without differencing

##### 📈 ARIMA Modeling
Model Selected

ARIMA(2,0,0)

Performance

. R²: ~0.72

. Residuals: White noise (Ljung–Box p > 0.05)

. Assumptions: Normality and homoscedasticity satisfied

#### Interpretation

Revenue depends primarily on the previous two months, modulated by seasonality.

##### 🔮 Revenue Forecast (Nov 2025 – Oct 2026)
Month	Forecast (₦)	Launch Suitability
. Dec 2025	1,800	Very Poor
. Feb 2026	28,700	Good
. Mar 2026	58,300	Excellent
. Apr 2026	43,600	Excellent
. Aug 2026	51,200	Excellent

Projected Annual Revenue: ₦275,200

### 🟢 Optimal Launch Timing
✅ Primary Recommendation

. March 2026

Highest forecasted revenue

. Low uncertainty

Sustained follow-through into April

Peak student engagement,

🟡 Alternative

August 2026

Strong new-session momentum

Slightly shorter revenue runway

#### 📌 Key Strategic Insights
1. Business Model Is Viable

 The decline is cyclical, not structural failure.

2. Single-Campus Ceiling

 Growth requires multi-university expansion.

3. Extreme Revenue Concentration

 Nearly 70% of revenue occurs in 4 months → requires cash reserves.

#### 📆 Marketing & Expansion Strategy
Hyper-Seasonal Marketing

Allocate 70% of budget to Jan–Feb and Jun–Jul

Pause acquisition during exams and vacations

##### Wave-Based Expansion

. Wave 1: March 2026 (3–5 universities)

. Wave 2: August 2026 (3–5 universities)

. Wave 3: March 2027 (10–15 universities)

💰 Cash Management Recommendations

. Maintain 9 months operating reserves

. Offer installment payments

. Develop off-peak revenue streams

. Align vendor payments with cycles

#### 🧩 Business Problems Solved
Problem	Resolution
Revenue panic	Proven cyclical, not failing
Expansion paralysis	Statistically optimal launch window
Investor skepticism	Predictable, explainable patterns
Cash-flow risk	Clear seasonal planning
🧾 Final Summary

UniHive-Africa’s revenue volatility is a feature of the education sector, not a failure of product-market fit. Time series analysis reveals strong academic calendar dependence, validates business viability, and identifies March as the optimal expansion window. With wave-based scaling and hyper-seasonal execution, UniHive-Africa is positioned for sustainable, data-driven growth across Nigerian universities.
