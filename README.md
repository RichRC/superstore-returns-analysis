# Superstore Returns Analysis

A comprehensive Tableau analysis identifying root causes of high return rates and providing actionable recommendations to reduce returned orders.

[![Tableau Public](https://img.shields.io/badge/Tableau-Public-blue)](https://public.tableau.com/app/profile/richard.rivera.cartagena/viz/Richard_Rivera_Cartagena_Storytelling_with_Data_Project/SuperstoreReturnsAnalysis?publish=yes)

---

## 📋 Project Overview

This project analyzes retail returns data from 2018-2021 to identify the root causes of a 5.9% return rate and develop strategies to reduce it to 4.5%. The analysis reveals three controllable factors driving returns: product-specific issues, geographic concentration, and operational volatility.

**Key Metrics:**
- 9,994 total orders analyzed
- 800 returned orders (5.9% return rate)
- $785K in returned merchandise
- Analysis period: 2018-2021

---

## 🎯 Business Problem

Superstore experiences 296 returned orders annually, representing significant operational costs and customer satisfaction issues. The CEO needs to understand:
- What is causing customers to return their orders?
- How can we reduce the volume of returned orders?
- Which factors are within our control to improve?

---

## 🔍 Analysis Approach

### Methodology

**Data Analysis:**
- Multi-dimensional analysis across product, geography, time, and customer segments
- Correlation analysis between sales volume and return rates
- Geographic clustering analysis to identify regional patterns
- Time-series analysis to detect seasonal vs. operational trends

**Tools Used:**
- Tableau Desktop for visualization and analysis
- Excel for data validation

**Key Performance Indicators:**
- **Return Rate:** Percentage of orders returned (best for comparisons)
- **Total Returns:** Count of returned orders (shows problem scale)
- **Returned Sales:** Dollar value of returns (financial impact)

---

## 📊 Key Findings

### Root Cause #1: Product-Specific Issues

Returns are **NOT proportional to sales volume**, indicating quality or description problems.

![return_rate_by_category.png](return_rate_by_category.png)

**Technology products show the highest return rate at 27.3%**, compared to Office Supplies (25.7%) and Furniture (25.6%).

![sales_vs_return_rate_by_category.png](sales_vs_return_rate_by_category.png)

Scatterplot analysis reveals specific sub-categories that over-return relative to their sales volume:

![total_sales_vs_returned_line_items_by_su_category.png](total_sales_vs_returned_line_items_by_su_category.png)

**Problem products:** Binders, Paper, and Tables return disproportionately high despite lower sales volumes, suggesting quality control or product description issues.

![sales_vs_return_rate_by_sub_category.png](sales_vs_return_rate_by_sub_category.png)

---

### Root Cause #2: Geographic Concentration

Western states show **2-3x higher return rates** than other regions.

![return_rate_by_state.png](return_rate_by_state.png)

**Critical Geographic Findings:**
- **Utah: 56.8%** return rate (highest)
- **California: 45.2%** return rate
- **Oregon: 44.7%** return rate

This geographic clustering strongly suggests distribution center or shipping issues specific to the Western region.

![return_rate_by_state_and_category.png](return_rate_by_state_and_category.png)

The state-by-category heatmap reveals that Technology products in Western states face particularly severe return issues, with Utah Technology returns at **60.3%** and Tennessee Technology at **60.0%**.

---

### Root Cause #3: Operational Volatility (Not Seasonal)

Return rates show **event-driven spikes** rather than seasonal patterns.

![return_rate_volatility_over_time.png](return_rate_volatility_over_time.png)

**Timeline Analysis:**
- **January 2019:** 42.7% spike (operational failure)
- **August 2019:** 38.9% spike  
- **October 2020:** 35.2% spike
- **2021:** Stabilized at 5-7% (proves controllability)

The 2021 stabilization demonstrates that returns are **operationally controllable**, not seasonally driven.

---

### Customer-Level Analysis

![return_rate_by_customer.png](return_rate_by_customer.png)

Analysis of customers with multiple orders reveals:
- **Hilary Holden: 100%** return rate
- **Sandra Glassco: 97.6%** return rate
- **Joni Blumstein: 94.7%** return rate

These high-return customers may indicate warranty abusers or product compatibility issues requiring targeted intervention.

---

## 📈 Interactive Dashboard

![returns_analysis_dashboard.png](returns_analysis_dashboard.png)

The **Returns Monitoring Dashboard** enables real-time tracking and root cause analysis through interactive filtering:

**Dashboard Components:**
1. **Total Sales vs. Returned Line Items** (Scatterplot) - Identifies volume-independent issues
2. **Return Rate by Category** (Bar Chart) - Product performance comparison
3. **Return Rate Volatility Over Time** (Line Chart) - Temporal pattern detection
4. **Return Rate by State** (Geographic Map) - Regional concentration visualization
5. **Return Rate by Customer** (Horizontal Bar) - Customer-level analysis
6. **KPI Cards** - Real-time metrics (Return Rate, Total Returns, Returned Sales)
7. **Dynamic Filters** - Year, Category, Region for drill-down analysis

**Dashboard Link:** [View Interactive Dashboard on Tableau Public](https://public.tableau.com/app/profile/richard.rivera.cartagena/viz/Richard_Rivera_Cartagena_Storytelling_with_Data_Project/SuperstoreReturnsAnalysis?publish=yes)

---

## 💡 Recommendations

### Three-Priority Action Plan

#### 1. **Audit Western Distribution Centers**
- Immediate inspection of Utah and California fulfillment operations
- Review packaging procedures and carrier performance
- Compare Western processes against Central region (lower return rates)

#### 2. **Enhance Technology Product Quality & Descriptions**
- Implement enhanced supplier quality control for Technology products
- Improve product descriptions for Binders, Paper, and Tables (sizing, specifications)
- Add product testing protocols before launch

#### 3. **Standardize 2021 Best Practices**
- Document operational procedures from 2021 (5-7% stable return rates)
- Implement standardized training across all facilities
- Deploy monthly monitoring for return spikes >9%

---

## 📅 Implementation Timeline

### Immediate (Week 1-2):
- Western distribution audit (Utah, California)
- Deploy Returns Monitoring Dashboard
- Document 2021 stabilization procedures

### Short-term (Month 1-3):
- Western fulfillment improvements (packaging, carriers)
- Technology product enhancements and testing
- Standardized training across all facilities

### Long-term (Ongoing):
- Monthly dashboard reviews tracking targets
- Rapid response protocol for return spikes >9%
- Quarterly performance assessments

---

## 📊 Expected Impact

**Financial Impact:**
- **Return Rate Reduction:** 5.9% → 4.5%
- **Annual Profit Improvement:** $70-80K
- **Customer Satisfaction:** Enhanced through better product quality and fulfillment

**Operational Benefits:**
- Real-time monitoring through dashboard
- Data-driven decision-making for returns
- Proactive issue detection and response

---

## 📁 Repository Contents

```
superstore-returns-analysis/
│
├── README.md                                          # This file
├── Sprint_5_Project_-_Story_Draft_.pdf                # Tableau Story structure
├── Superstore_Returns_Analysis_Presentation.pdf       # Full presentation deck
├── README_SuperstoreReturnsAnalysis_.rtf             # Project documentation
│
├── return_rate_by_category.png                        # Visualization 1
├── return_rate_by_customer.png                        # Visualization 2
├── return_rate_by_state_and_category.png             # Visualization 3
├── return_rate_by_state.png                          # Visualization 4
├── return_rate_volatility_over_time.png              # Visualization 5
├── returns_analysis_dashboard.png                     # Visualization 6
├── sales_vs_return_rate_by_category.png              # Visualization 7
├── sales_vs_return_rate_by_sub_category.png          # Visualization 8
└── total_sales_vs_returned_line_items_by_su_category.png  # Visualization 9
```

---

## 🚀 Getting Started

### Viewing the Analysis

1. **Interactive Dashboard:**
   - Visit the [Tableau Public link](https://public.tableau.com/app/profile/richard.rivera.cartagena/viz/Richard_Rivera_Cartagena_Storytelling_with_Data_Project/SuperstoreReturnsAnalysis?publish=yes)
   - Use filters to explore different dimensions (Year, Category, Region)
   - Click on data points for drill-down analysis

2. **Static Presentation:**
   - Review `Superstore_Returns_Analysis_Presentation.pdf` for the complete analysis

3. **Methodology:**
   - See `Sprint_5_Project_-_Story_Draft_.pdf` for the story structure

---

## 🎓 Skills Demonstrated

**Data Analysis:**
- Multi-dimensional analysis (product, geography, time, customer)
- Root cause analysis methodology
- Pattern recognition and clustering
- Correlation vs. causation assessment

**Data Visualization:**
- Dashboard design and development
- Scatterplot analysis for correlation
- Geographic heatmaps
- Time-series volatility charts
- KPI card design

**Business Communication:**
- Executive summary writing
- Data storytelling
- Actionable recommendations
- ROI quantification

**Tools & Technologies:**
- Tableau Desktop (advanced)
- Tableau Public (publishing)
- Data visualization best practices
- Interactive filtering and parameters

---

## 👤 Author

**Richard Rivera Cartagena**

- LinkedIn: [Connect with me](https://www.linkedin.com/in/yourprofile)
- Tableau Public: [View Profile](https://public.tableau.com/app/profile/richard.rivera.cartagena)
- Email: your.email@example.com

---

## 📄 License

This project is available for portfolio and educational purposes.

---

## 🙏 Acknowledgments

- Data Source: Superstore dataset (TripleTen Data Analytics Program)
- Project completed as part of Sprint 5: Storytelling with Data
- Analysis Period: January 2026

---

**Project Status:** ✅ Complete | **Last Updated:** January 2026

---

*This analysis demonstrates data-driven problem-solving, visual storytelling, and business impact quantification for product analytics and operations management roles.*
