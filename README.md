# UPI Transactions Analysis Dashboard | Tableau

## Problem Statement

Digital payment and transaction data can be used to understand transaction frequency, recorded amount distributions, customer age categories, payment methods, merchant activity and geographic patterns.

This project develops an interactive Tableau dashboard that enables users to examine transaction records across three complementary views and apply business-relevant categorical filters.

The dashboard answers the following questions:

- How many transactions are recorded for each customer age group?
- How do recorded transaction amounts vary across payment methods and merchants?
- How are recorded amounts distributed across cities?
- How do the results change when considering transaction status, purpose, payment method, payment mode or currency?
- How can selecting a merchant/payment-method combination or city update related visualizations?

The original dataset contains four currencies: EUR, GBP, INR and USD. Because exchange rates are not included, monetary comparisons and totals must be evaluated within a single currency or converted to a common currency using an explicitly defined, appropriate conversion method. A raw sum of differently denominated amounts is not a financial total.

## Tools & Technologies Used

- Tableau Desktop
- Microsoft Excel
- Tableau Hyper extract
- Tableau calculated fields
- IF / ELSEIF / ELSE conditional logic
- COUNT and SUM aggregations
- Geographic roles and generated coordinates
- Hierarchical categorical columns
- Dashboard filter actions
- Shared multi-select dropdown filters
- Interactive dashboard design

This project is implemented in Tableau rather than Power BI. Accordingly, the analytical calculations are Tableau expressions and native measure aggregations, not DAX.

## Project Architecture

~~~text
UPI Transactions Excel Workbook
             |
             v
       Sheet1 data source
             |
             v
       Tableau Hyper extract
             |
             v
  Age Group calculated dimension
             |
             v
       Three Tableau worksheets
             |
             v
 Transactions Analysis Dashboard
      + 5 shared dropdown filters
      + 3 generated filter actions
~~~

The packaged workbook contains a Tableau workbook definition and an embedded Hyper extract. The original data source references Sheet1 of the Excel workbook.

The extract supports portable viewing. Refreshing the extract from new data may require connecting to the source workbook in the local environment.

## Project Files

| File | Purpose |
|---|---|
| Transactions Analysis Dashboard.twbx | Original Tableau dashboard and embedded Hyper extract |
| UPI+Transactions (1)(2).xlsx | Original transaction dataset |

Only publish the source and embedded extract if authorized to share the transaction-level information. Account-number fields in the source require particular care.

## Dataset Overview

| Attribute | Value |
|---|---:|
| Source worksheet | Sheet1 |
| Transaction records | 20,000 |
| Distinct TransactionID values | 20,000 |
| Original fields | 19 |
| Calculated Tableau dimensions | 1 |
| Cities | 4 |
| Merchants | 5 |
| Payment methods | 3 |
| Transaction statuses | 2 |
| Payment modes | 2 |
| Currencies | 4 |
| Observed customer age range | 20–59 years |
| Earliest transaction date | 1 January 2024 |
| Latest transaction date | 30 December 2024 |
| Distinct recorded dates | 60 |

Each source row contains one transaction record. The age-group counts describe transaction records, not the number of unique customers.

The dataset spans most of 2024 but contains only 60 distinct recorded dates. It should not be assumed to represent complete daily transaction activity throughout the year.

### Data Dictionary

| Field Name | Description |
|---|---|
| TransactionID | Unique transaction identifier |
| TransactionDate | Recorded transaction date |
| Amount | Recorded amount in the row's Currency |
| BankNameSent | Sending bank name |
| BankNameReceived | Receiving bank name |
| RemainingBalance | Recorded remaining balance |
| City | Recorded transaction city |
| Gender | Recorded gender category |
| TransactionType | Transfer or Payment |
| Status | Success or Failed |
| DeviceType | Tablet, Laptop or Mobile |
| PaymentMethod | Phone Number, QR Code or UPI ID |
| MerchantName | Recorded merchant name |
| Purpose | Recorded transaction purpose |
| CustomerAge | Recorded customer age |
| PaymentMode | Instant or Scheduled |
| Currency | Currency code (EUR, GBP, INR or USD) |
| CustomerAccountNumber | Sensitive account reference field |
| MerchantAccountNumber | Sensitive merchant account reference field |

Tableau displays several source fields with user-friendly captions, such as Transaction ID, Customer Age, Merchant Name, Payment Method and Payment Mode.

Age Group is the additional Tableau-calculated categorical field.

## Steps Followed

### Step 1: Connect the Excel Dataset to Tableau

- Select the Microsoft Excel connector in Tableau.
- Connect to the transaction Excel workbook.
- Select Sheet1 as the data source.
- Review dimensions, measures and data types.

The saved Tableau data source confirms a single Excel Sheet1 relation.

### Step 2: Inspect and Validate the Source Data

The provided Excel source was independently profiled.

- All 20,000 TransactionID values are distinct.
- No empty values were identified across the 19 source fields.
- No exact duplicate rows were identified.
- All transaction dates are stored as dates.
- Amount values range numerically from 0.05 to 1,999.87, but the values have different currency units.
- CustomerAge ranges from 20 to 59.
- All four currencies are represented by 5,000 records each.
- Status contains 16,000 Success and 4,000 Failed records.

These checks establish the condition of the supplied file; they do not imply that prior cleaning operations occurred or that the records are representative of real payment activity.

### Step 3: Generate the Tableau Hyper Extract

The workbook uses an enabled Hyper extract and includes the extract inside the TWBX package.

The extract could not be queried independently because a compatible Hyper engine was unavailable during documentation. The chart definitions were verified from the packaged Tableau workbook, while numerical insights were calculated independently from the supplied Excel file.

### Step 4: Configure Tableau Dimensions and Measures

The fields used by the dashboard include:

- Region-like geographic dimension: City.
- Categorical dimensions: Payment Method, Merchant Name, Status, Purpose, Payment Mode, Currency and Age Group.
- Measure: Amount, aggregated using SUM.
- Transaction ID: a dimension counted using COUNT.
- Customer Age: a numerical input for deriving Age Group.

City is assigned Tableau's City geographic role, enabling the use of generated Latitude and Longitude fields.

Transaction Date is available as a date dimension, but it is not used in a time-series worksheet in this dashboard.

### Step 5: Create Age Group Using a Calculated Field

The original Tableau calculated field is named **Age Group**.

Original expression as saved in the workbook:

~~~tableau
if [CustomerAge]<= 25 then 'Age Group - A ( <= 25 )'
ELSEIF [CustomerAge]<=35 then 'Age Group - B( <= 35 )'
else 'Age Group - C' END
~~~

The calculation creates three categories based on the customer age of each row.

| Age group | Effective classification | Observed age range |
|---|---|---|
| A | Age <= 25 | 20–25 |
| B | Age > 25 and <= 35 | 26–35 |
| C | Age > 35 | 36–59 |

The first IF condition is evaluated before the ELSEIF condition. Therefore, age 25 belongs to Group A and age 35 belongs to Group B.

The ELSE group does not specify a maximum age. If future datasets contain missing or invalid ages, add an explicit validation condition rather than automatically classifying those records under C.

### Step 6: Create the Age Group Card Visual

Place Age Group on Columns and COUNT(Transaction ID) on Text using Automatic marks.

This generates a card-like text view of the transaction count associated with each recorded age category.

### Step 7: Create the Payment Method and Merchant Column Chart

Place Payment Method and Merchant Name on Columns and SUM(Amount) on Rows.

Use Payment Method on Color and the amount aggregation on Labels. This organizes merchants into payment-method groups.

The chart encodes summed numeric amounts, not a count of transactions. Currency selection is important because multiple currencies are present.

### Step 8: Create the Geographic Map

Assign City the appropriate geographical role and use generated Latitude and Longitude to plot the city marks.

Configure City on Detail and Color, with City and SUM(Amount) on Labels.

The map's title refers to Total Transactions by City, but the actual value displayed is the sum of transaction Amount, not transaction count.

The map should be interpreted by currency, or redesigned using COUNT(Transaction ID) for a directly comparable per-city transaction frequency metric.

### Step 9: Assemble the Tableau Dashboard

The dashboard is titled **Transactions Analysis Dashboard** and is saved as Dashboard 1.

The canvas uses a range-sizing layout of 420–1,150 pixels in width and 360–660 pixels in height.

The dashboard includes:

- A header with five multi-select dropdown filters.
- An upper age-group card-style summary.
- A geographic city map.
- A lower grouped column chart showing the amount by payment method and merchant.

The workbook contains three worksheets and one dashboard.

### Step 10: Configure Shared Dropdown Filters

Five shared categorical filters are included:

1. Status
2. Purpose
3. Payment Method
4. Currency
5. Payment Mode

The workbook's shared-view metadata includes all members of each of these filters by default. The visible dashboard filter cards are associated with the Column Chart worksheet.

The filters are designed for shared analysis, while actual cross-sheet synchronization should be verified in Tableau Desktop.

### Step 11: Configure Selection-Based Filter Actions

The workbook defines three generated filter actions, one from each worksheet.

- Card Visual: selection-based action.
- Column Chart: filtering by Merchant Name and Payment Method.
- Map Visal: filtering by City.

The actions activate on mark selection, target Dashboard 1 and use available source fields. Automatic clearing is enabled in their saved definitions.

Persisted target filters confirm the Column Chart and map selections can be linked to the other analytical views. The Card Visual action exists, but persisted target filter fields for it were not identified, so its complete runtime effect is not claimed.

### Step 12: Validate the Analytical Results

The workbook's actual calculated-field definition, marks, shelves, labels, dashboard layout, shared filters and generated filter actions were inspected.

All numerical examples in the README were independently derived from the supplied Excel file using the chart aggregation logic. The original Hyper extract and live interactions were not independently executed.

## Tableau Calculations & Measures

### [1] Transaction Count — Existing Aggregation

~~~tableau
COUNT([Transaction ID])
~~~

Expected unfiltered result: **20,000 transactions**

The Transaction ID field is non-null and unique in all supplied rows, so COUNT is equivalent to the number of transaction records in the full source.

The Card Visual computes this aggregation at the Age Group level.

### [2] Transaction Amount — Existing Aggregation

~~~tableau
SUM([Amount])
~~~

This aggregation is used in the grouped payment-method/merchant columns and the geographic city map.

The mathematical raw sum of all Amount values is 19,872,274.03. This number is only a reproduction of the workbook's unfiltered numeric aggregation. It is **not a monetary total**, because it combines EUR, GBP, INR and USD without conversion.

Valid per-currency amounts are:

| Currency | Transactions | SUM(Amount), in indicated currency |
|---|---:|---:|
| EUR | 5,000 | 4,875,336.23 EUR |
| GBP | 5,000 | 4,907,634.17 GBP |
| INR | 5,000 | 5,052,564.92 INR |
| USD | 5,000 | 5,036,738.71 USD |

These totals include records of both statuses. They describe recorded amounts rather than completed settlement values.

### [3] Age Group — Original Calculated Field

~~~tableau
if [CustomerAge]<= 25 then 'Age Group - A ( <= 25 )'
ELSEIF [CustomerAge]<=35 then 'Age Group - B( <= 35 )'
else 'Age Group - C' END
~~~

This row-level dimension is used to group transaction counts by customer age. Expected results using the supplied dataset:

| Age group | Transaction count | Share of records |
|---|---:|---:|
| A (<=25) | 3,000 | 15.00% |
| B (26–35) | 5,000 | 25.00% |
| C (>35) | 12,000 | 60.00% |
| **Total** | **20,000** | **100.00%** |

Note that Tableau's displayed captions may differ from the internal field name in the saved expression. The above calculation reproduces the original XML definition.

## Additional Tableau Calculations (Suggested Extensions)

The following expressions are recommended additions for future analysis. They are not separately defined custom calculated fields or KPI cards in the supplied workbook.

### A. Distinct Transaction Count

~~~tableau
COUNTD([Transaction ID])
~~~

Expected result: **20,000**.

This is a useful cross-check against the existing COUNT aggregation.

### B. Successful Transaction Count

~~~tableau
COUNT(
    IF [Status] = "Success" THEN [Transaction ID] END
)
~~~

Expected result: **16,000**.

### C. Failed Transaction Count

~~~tableau
COUNT(
    IF [Status] = "Failed" THEN [Transaction ID] END
)
~~~

Expected result: **4,000**.

### D. Transaction Success Rate

~~~tableau
IF COUNT([Transaction ID]) > 0 THEN
    COUNT(
        IF [Status] = "Success" THEN [Transaction ID] END
    ) / COUNT([Transaction ID])
END
~~~

Format as a percentage.

Expected full-source result: **80.00%**.

The calculation uses recorded status values. If additional statuses are introduced, clarify how they should affect the denominator.

### E. Transaction Failure Rate

~~~tableau
IF COUNT([Transaction ID]) > 0 THEN
    COUNT(
        IF [Status] = "Failed" THEN [Transaction ID] END
    ) / COUNT([Transaction ID])
END
~~~

Expected full-source result: **20.00%**.

### F. Currency-Safe Amount Measure

~~~tableau
IF COUNTD([Currency]) = 1 THEN
    SUM([Amount])
END
~~~

This proposed calculation returns an amount only when the current mark or aggregation context contains one currency. Format the output with the appropriate currency label.

It prevents treating an unconverted mixed-currency sum as meaningful. The original charts instead use the unrestricted SUM(Amount).

### G. Successful Amount by Currency

~~~tableau
IF COUNTD([Currency]) = 1 THEN
    SUM(
        IF [Status] = "Success" THEN [Amount] ELSE 0 END
    )
END
~~~

Expected values by currency:

| Currency | Recorded successful amount |
|---|---:|
| EUR | 3,879,934.76 EUR |
| GBP | 3,935,145.58 GBP |
| INR | 4,041,261.55 INR |
| USD | 4,019,145.06 USD |

Recorded successful amounts should not automatically be interpreted as final settled funds without further transaction reconciliation.

### H. Average Transaction Amount (Single Currency)

~~~tableau
IF COUNTD([Currency]) = 1 THEN
    AVG([Amount])
END
~~~

Examples:

| Currency | Average recorded amount |
|---|---:|
| EUR | 975.07 EUR |
| GBP | 981.53 GBP |
| INR | 1,010.51 INR |
| USD | 1,007.35 USD |

### I. Transaction Count Percentage

~~~tableau
COUNT([Transaction ID]) / TOTAL(COUNT([Transaction ID]))
~~~

This is a conceptual Percent of Total table calculation for comparing count shares across age groups, payment methods or cities.

The denominator depends on Tableau's addressing, partitioning and filters. The submitted workbook uses count labels without a saved percent-of-total table calculation.

### J. Transaction Month (Future Date Analysis)

~~~tableau
DATETRUNC('month', [Transaction Date])
~~~

This provides a month-level date field for a future chronological view. No existing dashboard chart uses Transaction Date.

## Dashboard Visualizations

The following descriptions document all three saved worksheets.

### [1] Number of Transactions by Age Groups

**Worksheet:** Card Visual

**Visual type:** Card-style text view

| Tableau shelf / encoding | Field |
|---|---|
| Columns | Age Group |
| Text | COUNT(Transaction ID) |
| Marks | Automatic |

| Age Group | Transaction count | Share |
|---|---:|---:|
| A (<=25) | 3,000 | 15.00% |
| B (26–35) | 5,000 | 25.00% |
| C (>35) | 12,000 | 60.00% |
| **Total** | **20,000** | **100.00%** |

**Purpose:** Examine the distribution of recorded transaction activity across three customer-age categories.

**Insight:** Group C contains the largest number of transactions, accounting for 60% of the dataset. Group A accounts for 15%. The values represent transaction records rather than unique customers or age-specific adoption rates.

The Age Group ranges are unequal, so the counts are not normalized for the number of years represented or the underlying population size.

**Interactivity:** The worksheet retains action filters for selected City and Merchant Name/Payment Method combinations.

## Snapshot 

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/e6ac5768-9c35-45f9-9f09-b6ef362cadf2" />

### [2] Transactions by Different Payment Methods and Merchants

**Worksheet:** Column Chart

**Visual type:** Grouped vertical column chart with nested categorical headers

| Tableau shelf / encoding | Field |
|---|---|
| Columns | Payment Method, then Merchant Name |
| Rows | SUM(Amount) |
| Color | Payment Method |
| Labels | SUM(Amount) |
| Marks | Automatic |

Three payment methods and five merchants produce 15 combinations in the source dataset.

The following table demonstrates the **raw numeric aggregation used by the original chart**. These values combine different currencies and are shown only to document the saved visual. They should not be interpreted as directly comparable monetary totals.

| Merchant | Phone Number | QR Code | UPI ID |
|---|---:|---:|---:|
| Amazon | 1,320,234.31 | 1,297,239.98 | 1,327,664.22 |
| Flipkart | 1,315,089.16 | 1,341,868.09 | 1,339,829.83 |
| IRCTC | 1,329,599.35 | 1,302,106.41 | 1,354,632.99 |
| Swiggy | 1,340,522.94 | 1,311,271.69 | 1,294,059.10 |
| Zomato | 1,334,596.40 | 1,336,858.22 | 1,326,701.34 |

Use the Currency dropdown to restrict the visualization before making monetary comparisons. For example, the INR-only payment-method totals are:

| Payment method | Transactions | Recorded amount |
|---|---:|---:|
| Phone Number | 1,667 | 1,706,785.86 INR |
| QR Code | 1,667 | 1,667,044.26 INR |
| UPI ID | 1,666 | 1,678,734.80 INR |
| **Total** | **5,000** | **5,052,564.92 INR** |

**Purpose:** Compare amounts associated with payment methods and merchants within a consistent currency.

**Key insights:**

- The full dataset contains nearly equal transaction counts for the three payment methods.
- Each of the five merchants appears in exactly 4,000 source records.
- In the INR subset, Phone Number has the highest recorded aggregate amount among the three methods.
- The original chart includes failed transactions unless the Status filter is restricted.

**Interactivity:** Selecting a merchant/payment-method bar triggers the corresponding generated action filter on the age-group card and geographic map.

## Snapshot 

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/ec360373-3b67-4ce8-8aa0-760df93c0853" />

### [3] Total Transactions by City

**Worksheet:** Map Visal (saved worksheet name)

**Visual type:** Symbol-style geographic map

| Tableau shelf / encoding | Field |
|---|---|
| Columns | Longitude (generated) |
| Rows | Latitude (generated) |
| Detail | City |
| Color | City |
| Label | City and SUM(Amount) |
| Marks | Automatic |

The map uses Tableau-generated geographic coordinates and applies distinct colors for the city categories.

| City | Transaction count | Currency in this dataset | Recorded amount |
|---|---:|---|---:|
| Bangalore | 5,000 | EUR | 4,875,336.23 EUR |
| Delhi | 5,000 | USD | 5,036,738.71 USD |
| Hyderabad | 5,000 | GBP | 4,907,634.17 GBP |
| Mumbai | 5,000 | INR | 5,052,564.92 INR |

**Purpose:** Display the geographic distribution of recorded transaction activity and amounts.

**Important interpretation:** The original title mentions Total Transactions, but the actual labels use SUM(Amount), not COUNT(Transaction ID). Each city is associated exclusively with a different currency in the supplied data. Therefore, the amount labels cannot be meaningfully ranked across cities without currency conversion.

**Insight:** All four cities have exactly 5,000 records, representing 25% of the dataset each.

**Potential improvement:** Use transaction count for a directly comparable map or rename the visual to Recorded Transaction Amount by City and retain currency-specific labels.

Selecting a city is configured to filter the grouped column chart and the age-group card.

## Snapshot 

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/80c8bf7f-0d8d-4794-ac30-1fc535451bb9" />

## Dashboard Filters & Interactivity

### 1. Shared Dropdown Filters

The saved dashboard contains five multi-select dropdown filter cards.

| Filter | Recorded values | Purpose |
|---|---|---|
| Status | Failed, Success | Distinguish recorded transaction outcomes |
| Purpose | Bill Payment, Food, Others, Shopping, Travel | Filter by transaction purpose |
| Payment Method | Phone Number, QR Code, UPI ID | Select a payment method |
| Currency | EUR, GBP, INR, USD | Restrict monetary analysis to a currency |
| Payment Mode | Instant, Scheduled | Compare payment mode |

The workbook's shared-view specification includes all members by default. All five filter cards are displayed at the top of the dashboard and refer to the Column Chart worksheet.

The Currency filter is particularly important because amounts are not normalized across currencies.

### 2. Dashboard Filter Actions

| Action | Source worksheet | Saved target-filter evidence |
|---|---|---|
| Filter 1 | Card Visual | Selection action is defined; persistent target filters were not identified |
| Filter 2 | Column Chart | Merchant Name/Payment Method filters on Card Visual and Map Visal |
| Filter 3 | Map Visal | City filters on Card Visual and Column Chart |

The three generated filter actions activate on selection and reference Dashboard 1. Automatic clearing is enabled.

Example exploration:

1. Select INR from the Currency dropdown.
2. Select Success from Status to restrict the analysis to recorded successful transactions.
3. Select a particular payment-method and merchant mark on the grouped columns.
4. Review the corresponding age-group count and city map.
5. Clear mark selections and dropdown filters to restore a broader view.

Live action and shared-filter behavior should be checked in Tableau Desktop.

## Dashboard Snapshot

<img width="1366" height="768" alt="image" src="https://github.com/user-attachments/assets/20a562e1-fc30-401e-9899-7ddf96e82b28" />

## Insights

The following results describe the provided Excel source data, not a direct query of the embedded Tableau extract.

### [1] Transaction Status

| Status | Transaction records | Share |
|---|---:|---:|
| Success | 16,000 | 80.00% |
| Failed | 4,000 | 20.00% |
| **Total** | **20,000** | **100.00%** |

The dataset contains four successful records for every failed record. This is a descriptive sample rate, not a verified real-world UPI success rate.

### [2] Payment Method Distribution

| Payment method | Transaction records |
|---|---:|
| Phone Number | 6,667 |
| QR Code | 6,667 |
| UPI ID | 6,666 |

Transaction counts are almost identical across the three recorded methods.

### [3] Merchant Distribution

| Merchant | Transaction records |
|---|---:|
| Amazon | 4,000 |
| Flipkart | 4,000 |
| IRCTC | 4,000 |
| Swiggy | 4,000 |
| Zomato | 4,000 |

Each merchant accounts for 20% of all source records. These counts should not be interpreted as market shares.

### [4] Geographic Distribution

| City | Transactions | Share of source records |
|---|---:|---:|
| Bangalore | 5,000 | 25.00% |
| Delhi | 5,000 | 25.00% |
| Hyderabad | 5,000 | 25.00% |
| Mumbai | 5,000 | 25.00% |

The four cities are equally represented by transaction count. Since each city is paired with a different currency, unconverted monetary rankings are unsuitable.

### [5] Age Group Distribution

Group C (>35) represents 60% of the records. Group B represents 25%, and Group A represents 15%.

The largest group cannot be assumed to have the highest adoption or usage rate, since the dataset does not provide the size of the eligible population for each age group.

### [6] Payment Mode Distribution

| Payment mode | Transaction records |
|---|---:|
| Instant | 10,000 |
| Scheduled | 10,000 |

The supplied data contains an equal number of instant and scheduled transaction records.

### [7] Other Source Dimensions

| Dimension | Distribution |
|---|---|
| Transaction Type | 10,000 Transfer; 10,000 Payment |
| Gender | 10,000 Female; 10,000 Male |
| Device Type | 6,667 Tablet; 6,667 Laptop; 6,666 Mobile |
| Purpose | 4,000 records for each of the five purposes |

These are additional aggregate findings, not standalone charts in the workbook.

### [8] Dataset Limitations and Confounding

The source displays strongly structured categorical patterns:

- Each city corresponds to exactly one currency.
- All 4,000 failed records belong to one merchant category; the other four merchant categories contain only successful records.
- Every merchant category corresponds to exactly one purpose category.
- The dataset has balanced counts across cities, merchants, purposes, gender, payment mode and currency.
- There are only 60 distinct recorded dates across the reported period.

These patterns may reflect how the practice dataset was generated. The workbook does not establish real-world merchant, city or demographic performance. Do not attribute failure rates or payment behavior to particular companies or groups on the basis of these data.

## How to Use the Dashboard

1. Open the TWBX file in Tableau Desktop.
2. Navigate to Dashboard 1.
3. Use Currency to restrict amount-based views to a consistent currency.
4. Select Status, Purpose, Payment Method or Payment Mode as needed.
5. Click a merchant/payment-method bar or city mark to explore related views.
6. Clear selections and filters to restore the broader view.
7. Open each worksheet to inspect the original dimensions and measures.
8. Update the Excel data connection and refresh the Hyper extract if source data changes.
9. Verify the live filter behavior and data values in Tableau before drawing conclusions.

## Privacy & Responsible Data Sharing

The source workbook contains transaction IDs and customer and merchant account-number fields. The packaged Hyper extract may also include those fields even though they are not placed on the dashboard.

Before publishing to GitHub or Tableau Public:

- Confirm the dataset is authorized for public sharing.
- Remove or adequately de-identify account-number fields and other sensitive identifiers from a public portfolio copy.
- Rebuild the extract from the privacy-reviewed data; hiding a field in Tableau does not necessarily remove it from the extract.
- Prefer aggregate screenshots or a reviewed aggregate dataset when detailed transaction records are not required.
- Avoid interpreting the practice data as verified real-world payment performance.

## Skills Demonstrated

- Excel-to-Tableau data connection
- Hyper extract management
- Data profiling and validation
- Conditional calculated fields using IF and ELSEIF
- Categorical age grouping
- COUNT and SUM aggregations
- Grouped column-chart creation
- Geographic roles and map visualizations
- Card-style text marks
- Multi-select shared filters
- Dashboard filter actions
- Currency-aware interpretation of transaction metrics
- Interactive analytical dashboard development

## Future Enhancements

- Add dedicated transaction-count, success-rate and failure-rate KPI cards.
- Include separate amount measures for each currency.
- If cross-currency comparisons are genuinely needed, use authorized exchange-rate data and a documented conversion date and base currency.
- Add a chronological month-by-month transaction view.
- Rename amount-based chart titles to avoid confusing sums with transaction counts.
- Use a transaction-count map to compare city activity without currency differences.
- Add a safe, privacy-reviewed extract for public portfolio distribution.
- Verify that all generated actions and shared filters respond as intended.
- Use a more representative dataset before evaluating real-world merchant performance.

These are proposed improvements, not features already implemented in the supplied workbook.

## Repository Structure

~~~text
Transactions-Analysis-Tableau/
├── README.md
├── Transactions Analysis Dashboard.twbx
├── UPI+Transactions (1).xlsx 
└── Screenshots/
    └── Transactions_Analysis_Dashboard.png 
~~~

## Conclusion

The Transactions Analysis Dashboard demonstrates how Tableau can transform a structured transaction dataset into an interactive report.

Using an embedded Hyper extract, a conditional age-group calculated field, three analytical visualizations, five shared categorical filters and three generated action definitions, the project supports exploration of transaction counts, payment-method/merchant amounts and city-level patterns.

The documentation emphasizes the distinction between transaction count and transaction amount, the need to avoid unconverted mixed-currency financial totals, the limits of the supplied sample and responsible publication of transaction data.

---

**Author:** Preetham Chinthakindi

**Tools:** Tableau | Microsoft Excel | Tableau Hyper | Calculated Fields | Interactive Dashboards
