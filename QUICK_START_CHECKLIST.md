# Quick Start Checklist - Power BI Dashboard

## ✅ Step-by-Step Checklist

### 1. Open Power BI Desktop
- [ ] Launch Power BI Desktop application
- [ ] You should see a blank canvas with "Get data" option

### 2. Load CSV Data
- [ ] Click **Get Data** button (or File → Get Data → Text/CSV)
- [ ] Navigate to: `/Users/shafay11aug/Documents/Executive KPI & Budget Analysis/`
- [ ] Select `budget_actuals.csv`
- [ ] Click **Load** (or **Transform Data** to open Power Query Editor)

### 3. Power Query Transformations (Step A)
- [ ] Open Power Query Editor (if not already open)
- [ ] **Fix Date Type**: Select Date column → Data Type → Date
- [ ] **Remove Blanks**: Home → Remove Rows → Remove Blank Rows
- [ ] **Verify Column Names**: Date, Department, Project, Budget, Actual, Revenue, Cost, Region
- [ ] **Create Month/Year Column**: 
  - Add Column → Date → Month → Name of Month
  - Add Column → Date → Year
- [ ] Click **Close & Apply** to load data

### 4. Create DAX Measures (Step B)
Right-click on **Budget_Actuals** table → **New Measure** for each:

- [ ] **Total Budget**
  ```dax
  Total Budget = SUM(Budget_Actuals[Budget])
  ```

- [ ] **Total Actual**
  ```dax
  Total Actual = SUM(Budget_Actuals[Actual])
  ```

- [ ] **Variance**
  ```dax
  Variance = [Total Actual] - [Total Budget]
  ```

- [ ] **Variance %**
  ```dax
  Variance % = DIVIDE([Total Actual] - [Total Budget], [Total Budget], 0)
  ```

- [ ] **Total Revenue**
  ```dax
  Total Revenue = SUM(Budget_Actuals[Revenue])
  ```

- [ ] **Total Cost**
  ```dax
  Total Cost = SUM(Budget_Actuals[Cost])
  ```

- [ ] **Profit**
  ```dax
  Profit = [Total Revenue] - [Total Cost]
  ```

### 5. Create Visuals (Step C)

#### KPI Cards (4 cards in a row)
- [ ] **Card 1**: Total Budget (format as Currency $)
- [ ] **Card 2**: Total Actual (format as Currency $)
- [ ] **Card 3**: Variance % (format as Percentage, add conditional formatting)
- [ ] **Card 4**: Profit (format as Currency $)

#### Line Chart
- [ ] **Visual**: Line Chart
- [ ] **Axis**: Date
- [ ] **Values**: Total Budget, Total Actual
- [ ] **Title**: "Budget vs Actual Over Time"

#### Bar Chart
- [ ] **Visual**: Clustered Bar Chart
- [ ] **Axis**: Project
- [ ] **Values**: Variance
- [ ] **Title**: "Variance by Project"
- [ ] **Sort**: Descending by Variance

#### Table
- [ ] **Visual**: Table
- [ ] **Columns**: Project, Total Budget, Total Actual, Variance %
- [ ] **Title**: "Project Performance Summary"
- [ ] **Format**: Currency for Budget/Actual, Percentage for Variance %
- [ ] **Conditional Formatting**: Red if Variance % < 0, Green if >= 0

#### Slicers (3 slicers)
- [ ] **Slicer 1**: Date (Date range type)
- [ ] **Slicer 2**: Project (Dropdown/List)
- [ ] **Slicer 3**: Region (Dropdown/List)

#### Text Box
- [ ] **Visual**: Text Box
- [ ] **Title**: "Key Insights"
- [ ] **Content**: Add insights about over-budget projects, profitability, etc.

### 6. Formatting & Polish (Step D)
- [ ] Apply conditional formatting to Variance % (red/green)
- [ ] Format all currency fields consistently ($)
- [ ] Format percentages (2 decimal places)
- [ ] Add clear titles to all visuals
- [ ] Arrange visuals in professional layout
- [ ] Add dashboard title: "Executive KPI & Budget Analysis Dashboard"

### 7. Save & Test
- [ ] **Save**: File → Save As → `Executive_KPI_Budget_Analysis.pbix`
- [ ] **Test Filters**: Use slicers to filter data
- [ ] **Verify Calculations**: Check that measures calculate correctly
- [ ] **Check Formatting**: Ensure all visuals display properly

## 🎯 Quick Tips

- **Power Query**: Use Transform Data to clean data before loading
- **DAX**: Measures appear in the Fields pane under your table
- **Visuals**: Drag fields from Fields pane onto canvas or use Visualizations pane
- **Formatting**: Right-click visuals → Format visual for styling options
- **Conditional Formatting**: Format pane → Conditional formatting → Background color

## 📊 Expected Results

After completing all steps, you should have:
- ✅ 7 DAX measures created
- ✅ 4 KPI cards showing key metrics
- ✅ 1 Line chart showing trends
- ✅ 1 Bar chart showing variance
- ✅ 1 Table with project details
- ✅ 3 Interactive slicers
- ✅ 1 Text box with insights
- ✅ Professional formatting with conditional colors

## 🆘 Troubleshooting

**Issue**: Can't see measures in Fields pane
- **Solution**: Make sure you created measures (not calculated columns). Measures appear with a calculator icon.

**Issue**: Date column not recognized
- **Solution**: In Power Query, change data type to Date before loading.

**Issue**: Conditional formatting not working
- **Solution**: Select the visual → Format pane → Conditional formatting → Choose the column → Set rules.

**Issue**: Visuals not updating with slicers
- **Solution**: Ensure all visuals are on the same page and slicers are connected (default behavior).

---

**Ready to start?** Open Power BI Desktop and begin with Step 1!

