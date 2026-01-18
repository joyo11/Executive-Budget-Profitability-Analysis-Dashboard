# Power BI Setup Guide - Executive KPI & Budget Analysis Dashboard

## Step A: Power Query - Data Cleaning and Transformation

### 1. Load CSV Data
- Open Power BI Desktop
- Click **Get Data** → **Text/CSV**
- Select `budget_actuals.csv`
- Click **Load** (or **Transform Data** to open Power Query Editor)

### 2. Power Query Transformations

#### Fix Date Type
- In Power Query Editor, select the **Date** column
- Click **Data Type** dropdown → Select **Date**
- If prompted, click **Replace Current** to convert the column

#### Remove Blanks
- Select all columns (Ctrl+A or Cmd+A)
- Go to **Home** tab → **Remove Rows** → **Remove Blank Rows**
- Alternatively, filter each column to remove null values

#### Rename Columns Cleanly
- Right-click each column header → **Rename**
- Ensure column names are clean (they should already be: Date, Department, Project, Budget, Actual, Revenue, Cost, Region)
- Remove any spaces or special characters if needed

#### Create Month/Year Column
- Select the **Date** column
- Go to **Add Column** tab → **Date** → **Month** → **Name of Month** (creates Month Name)
- Go to **Add Column** tab → **Date** → **Year** (creates Year)
- Optionally, create a combined column:
  - **Add Column** → **Custom Column**
  - Column name: `MonthYear`
  - Formula: `[Date].[MonthName] & " " & Text.From([Date].[Year])`
  - Or simpler: `Date.MonthName([Date]) & " " & Text.From(Date.Year([Date]))`

#### Apply & Close
- Click **Close & Apply** to load the transformed data into Power BI

**✅ Power Query Skills Demonstrated:**
- Data type conversion
- Data cleaning (removing blanks)
- Column renaming
- Date transformations (Month/Year extraction)

---

## Step B: DAX Measures - KPI Calculations

### Create Measures in Power BI

1. Right-click on the **Budget_Actuals** table → **New Measure**

2. Create the following measures one by one:

#### Measure 1: Total Budget
```dax
Total Budget = SUM(Budget_Actuals[Budget])
```

#### Measure 2: Total Actual
```dax
Total Actual = SUM(Budget_Actuals[Actual])
```

#### Measure 3: Variance
```dax
Variance = [Total Actual] - [Total Budget]
```

#### Measure 4: Variance %
```dax
Variance % = DIVIDE([Total Actual] - [Total Budget], [Total Budget], 0)
```
*Note: The DIVIDE function handles division by zero gracefully*

#### Measure 5: Total Revenue
```dax
Total Revenue = SUM(Budget_Actuals[Revenue])
```

#### Measure 6: Total Cost
```dax
Total Cost = SUM(Budget_Actuals[Cost])
```

#### Measure 7: Profit
```dax
Profit = [Total Revenue] - [Total Cost]
```

**✅ DAX Skills Demonstrated:**
- SUM aggregations
- Measure references (using other measures in calculations)
- DIVIDE function for safe division
- Variance analysis calculations

---

## Step C: Visuals - Executive Dashboard (1-Page Layout)

### Dashboard Layout Structure

Create a single-page dashboard with the following layout:

```
┌─────────────────────────────────────────────────────────┐
│  Executive KPI & Budget Analysis Dashboard              │
├─────────────────────────────────────────────────────────┤
│  [KPI Cards Row]                                        │
│  ┌──────┐ ┌──────┐ ┌──────┐ ┌──────┐                   │
│  │Budget│ │Actual│ │Var % │ │Profit│                   │
│  └──────┘ └──────┘ └──────┘ └──────┘                   │
├─────────────────────────────────────────────────────────┤
│  [Slicers Row]                                          │
│  Date │ Project │ Region                                │
├─────────────────────────────────────────────────────────┤
│  [Line Chart]              │ [Bar Chart]                │
│  Budget vs Actual          │ Variance by Project       │
│  Over Time                 │                           │
├─────────────────────────────────────────────────────────┤
│  [Table]                                                 │
│  Project | Budget | Actual | Variance %                 │
├─────────────────────────────────────────────────────────┤
│  [Key Insights Text Box]                                │
└─────────────────────────────────────────────────────────┘
```

### Visual 1: KPI Cards (4 cards)

**Card 1: Total Budget**
- Visual: **Card**
- Field: `Total Budget` (measure)
- Format: Currency ($)
- Title: "Total Budget"

**Card 2: Total Actual**
- Visual: **Card**
- Field: `Total Actual` (measure)
- Format: Currency ($)
- Title: "Total Actual"

**Card 3: Variance %**
- Visual: **Card**
- Field: `Variance %` (measure)
- Format: Percentage (2 decimal places)
- Title: "Variance %"
- Conditional formatting: Red if negative, Green if positive

**Card 4: Profit**
- Visual: **Card**
- Field: `Profit` (measure)
- Format: Currency ($)
- Title: "Total Profit"

### Visual 2: Line Chart - Budget vs Actual Over Time

- Visual: **Line Chart**
- Axis: `Date` (or `MonthYear` if created)
- Values:
  - `Total Budget` (measure)
  - `Total Actual` (measure)
- Title: "Budget vs Actual Over Time"
- Legend: Show legend
- Format: Clean, professional colors (e.g., Blue for Budget, Orange for Actual)

### Visual 3: Bar Chart - Variance by Project

- Visual: **Clustered Bar Chart**
- Axis: `Project`
- Values: `Variance` (measure)
- Title: "Variance by Project"
- Sort: Descending by Variance
- Conditional formatting: Red bars for negative (over budget), Green for positive (under budget)

### Visual 4: Table - Project Details

- Visual: **Table**
- Columns:
  - `Project`
  - `Total Budget` (measure)
  - `Total Actual` (measure)
  - `Variance %` (measure)
- Title: "Project Performance Summary"
- Format:
  - Budget & Actual: Currency
  - Variance %: Percentage with conditional formatting
  - Conditional formatting for Variance %:
    - Red background if Variance % < 0 (over budget)
    - Green background if Variance % >= 0 (under budget)

### Visual 5: Slicers (3 slicers)

**Slicer 1: Date**
- Visual: **Slicer**
- Field: `Date`
- Type: Between (date range)
- Title: "Date Range"

**Slicer 2: Project**
- Visual: **Slicer**
- Field: `Project`
- Type: Dropdown or List
- Title: "Project"

**Slicer 3: Region**
- Visual: **Slicer**
- Field: `Region`
- Type: Dropdown or List
- Title: "Region"

### Visual 6: Key Insights Text Box

- Visual: **Text Box**
- Content:
```
Key Insights:
• Monitor projects with negative variance (over budget)
• Track revenue vs cost trends for profitability
• Use filters to drill down by region, project, or date
• Variance % shows percentage deviation from budget
```

**✅ Dashboard Design Skills Demonstrated:**
- Executive-facing dashboard design
- Interactive filters (slicers)
- Multiple chart types (cards, line, bar, table)
- Conditional formatting for quick insights
- Professional layout and formatting

---

## Step D: Business Framing & Formatting

### Conditional Formatting

#### For Variance % Column in Table:
1. Select the table visual
2. Go to **Format** pane → **Conditional formatting**
3. Select `Variance %` column
4. Choose **Background color** or **Data bars**
5. Set rules:
   - If Variance % < 0: Red background (over budget)
   - If Variance % >= 0: Green background (under budget)

#### For Variance Card:
1. Select the Variance % card
2. Format → Conditional formatting → Font color
3. Set rules based on value

### Titles and Labels

- **Dashboard Title**: "Executive KPI & Budget Analysis Dashboard"
- **Section Titles**: Clear, descriptive titles for each visual
- **Axis Labels**: Properly formatted (dates, currency, percentages)

### Key Insights Text Box

Add a text box with:
- Title: "Key Insights"
- Content highlighting:
  - Over-budget projects identification
  - Profitability trends
  - How to use filters
  - Key metrics explanation

### Final Formatting Checklist

- [ ] All visuals have clear titles
- [ ] Currency formatted consistently ($)
- [ ] Percentages show 2 decimal places
- [ ] Dates formatted clearly
- [ ] Conditional formatting applied (red/green)
- [ ] Dashboard is clean and professional
- [ ] Slicers are easily accessible
- [ ] Text box with insights is visible

---

## Export & Presentation

### Save Your Power BI File
- File → Save As → `Executive_KPI_Budget_Analysis.pbix`

### For Portfolio/Resume:
- Take screenshots of the dashboard
- Document the DAX measures used
- Highlight Power Query transformations
- Mention interactive filtering capabilities

**✅ Complete Project Skills:**
- Power Query for ETL
- DAX for calculations
- Dashboard design
- Data visualization
- Business intelligence best practices

