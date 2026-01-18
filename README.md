# Executive KPI & Budget Analysis Dashboard | Power BI

## Project Overview

This Power BI dashboard provides executive-level insights into budget performance, actual spending, and variance analysis across multiple departments, projects, and regions. The dashboard enables data-driven decision-making through interactive visualizations and real-time KPI tracking.

## Dataset

**File:** `budget_actuals.csv`

**Columns:**
- `Date`: Transaction date (YYYY-MM-DD format)
- `Department`: Department name (e.g., Construction A, Engineering, IT Services)
- `Project`: Project identifier (e.g., Project Alpha, Project Beta)
- `Budget`: Budgeted amount ($)
- `Actual`: Actual spending ($)
- `Revenue`: Revenue generated ($)
- `Cost`: Total costs ($)
- `Region`: Geographic region (East, West, North, South, Central)

**Data Coverage:**
- Time Period: January 2024 - April 2024
- Departments: 12 departments (Construction A/B, Engineering, Operations, IT Services, Marketing, Sales, HR, Finance, R&D, Legal)
- Projects: 24 unique projects
- Regions: 5 regions (East, West, North, South, Central)
- Total Records: 96 data points

## Key Features

### 1. Power Query Transformations
- Data type conversion (Date formatting)
- Data cleaning (removing blanks)
- Column renaming and standardization
- Date transformations (Month/Year extraction)

### 2. DAX Measures
- **Total Budget**: Sum of all budgeted amounts
- **Total Actual**: Sum of all actual spending
- **Variance**: Difference between Actual and Budget
- **Variance %**: Percentage variance from budget
- **Total Revenue**: Sum of all revenue
- **Total Cost**: Sum of all costs
- **Profit**: Revenue minus Cost

### 3. Dashboard Visualizations
- **KPI Cards**: Budget, Actual, Variance %, Profit
- **Line Chart**: Budget vs Actual trends over time
- **Bar Chart**: Variance analysis by project
- **Data Table**: Detailed project performance with conditional formatting
- **Interactive Slicers**: Date range, Project, Region filters

### 4. Business Intelligence Features
- Conditional formatting (red/green for over/under budget)
- Executive-friendly layout
- Real-time filtering and drill-down capabilities
- Key insights text box

## Skills Demonstrated

### Technical Skills
- ✅ **Power Query**: Data cleaning, transformation, and ETL processes
- ✅ **DAX**: Advanced calculations and measure creation
- ✅ **Data Visualization**: Multiple chart types and formatting
- ✅ **Dashboard Design**: Executive-facing, interactive dashboards

### Business Skills
- ✅ **Financial Analysis**: Budget vs Actual variance analysis
- ✅ **KPI Tracking**: Key performance indicators monitoring
- ✅ **Data-Driven Decision Making**: Interactive filtering and insights
- ✅ **Executive Reporting**: Clean, professional presentation

## Use Cases

This dashboard is ideal for:
- **Group PMX (Product Management & Experience)**: Project performance tracking
- **Consulting**: Client budget analysis and recommendations
- **Analytics**: Financial data analysis and reporting
- **Executive Reporting**: High-level KPI monitoring

## Setup Instructions

1. **Load Data**: Import `budget_actuals.csv` into Power BI Desktop
2. **Follow Guide**: See `POWER_BI_SETUP_GUIDE.md` for detailed step-by-step instructions
3. **Create Measures**: Add all 7 DAX measures as specified
4. **Build Dashboard**: Create visuals following the layout guide
5. **Format**: Apply conditional formatting and professional styling

## Files Included

- `budget_actuals.csv` - Source dataset
- `POWER_BI_SETUP_GUIDE.md` - Complete setup instructions
- `README.md` - Project documentation

## Next Steps

1. Open Power BI Desktop
2. Follow the setup guide to create the dashboard
3. Customize visuals and formatting as needed
4. Export screenshots for portfolio/resume
5. Document your process and insights

---

**Project Type:** Power BI Dashboard  
**Complexity:** Intermediate  
**Time Estimate:** 2-3 hours  
**Target Audience:** Executives, Finance Teams, Project Managers

