# Data Warehouse Table Types

In dimensional modeling (Kimball methodology—the foundation for Microsoft Fabric Data Warehouse and Power BI star schemas), tables are categorized by the role they play in storing measurements versus descriptive context.

Here is a breakdown of the primary warehouse table types, along with three concrete sample tables for each.

---

### 1. Fact Table (Standard / Measurable Fact)

A **Fact table** stores quantitative, numeric measurements (facts) produced by a business process or event, alongside foreign keys pointing to dimension tables. Fact tables are typically narrow (few columns) and deep (millions or billions of rows).

**Example 1: `FactSales` (Retail Transactions)**

| SaleDateKey | CustomerKey | ProductKey | StoreKey | Quantity | UnitPrice | SalesAmount |
| --- | --- | --- | --- | --- | --- | --- |
| 20261201 | 1042 | 501 | 12 | 2 | 50.00 | 100.00 |
| 20261201 | 1089 | 504 | 12 | 1 | 240.00 | 240.00 |
| 20261202 | 1042 | 509 | 15 | 5 | 10.00 | 50.00 |

**Example 2: `FactInventorySnapshot` (Periodic Daily Warehouse Stock)**

| SnapshotDateKey | WarehouseKey | ProductKey | QuantityOnHand | StockValueUSD |
| --- | --- | --- | --- | --- |
| 20261201 | 3 | 501 | 420 | 14,700.00 |
| 20261201 | 3 | 504 | 85 | 12,750.00 |
| 20261202 | 3 | 501 | 395 | 13,825.00 |

**Example 3: `FactWebsiteTraffic` (Digital Analytics)**

| DateKey | PageKey | TrafficSourceKey | PageViews | UniqueVisitors | SessionDurationSec |
| --- | --- | --- | --- | --- | --- |
| 20261201 | 10 | 2 | 14,200 | 9,850 | 482,800 |
| 20261201 | 14 | 5 | 3,150 | 2,410 | 195,300 |
| 20261202 | 10 | 2 | 15,600 | 10,400 | 510,120 |

---

### 2. Dimension Table

A **Dimension table** stores the descriptive attributes ("who, what, where, when") used to filter, group, and label the numbers in fact tables. Dimension tables are typically wide (many descriptive columns) and shallow (fewer rows), using a surrogate primary key (`*Key`).

**Example 1: `DimCustomer` (Type 2 SCD Customer Dimension)**

| CustomerKey *(PK)* | CustomerCode *(NK)* | CustomerName | City | LoyaltyTier | EffectiveStartDate | EffectiveEndDate | IsCurrent |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1041 | CUST-01 | Amal Perera | Colombo | Silver | 2025-01-01 | 2026-06-30 | 0 |
| 1042 | CUST-01 | Amal Perera | Kandy | Gold | 2026-07-01 | 9999-12-31 | 1 |
| 1089 | CUST-02 | Maya Silva | Galle | Platinum | 2025-03-15 | 9999-12-31 | 1 |

**Example 2: `DimProduct` (Product Catalog Dimension)**

| ProductKey *(PK)* | ProductSKU | ProductName | Category | Brand | UnitCost |
| --- | --- | --- | --- | --- | --- |
| 501 | SKU-9001 | Wireless Mouse | Peripherals | LogiTech | 22.00 |
| 504 | SKU-9044 | 27-Inch Monitor | Displays | Dell | 150.00 |
| 509 | SKU-9102 | USB-C Cable | Accessories | Anker | 4.50 |

**Example 3: `DimDate` (Calendar Dimension)**

| DateKey *(PK)* | FullDate | DayName | MonthName | Quarter | FiscalYear | IsWeekend |
| --- | --- | --- | --- | --- | --- | --- |
| 20261201 | 2026-12-01 | Tuesday | December | Q4 | FY2027 | 0 |
| 20261205 | 2026-12-05 | Saturday | December | Q4 | FY2027 | 1 |
| 20261206 | 2026-12-06 | Sunday | December | Q4 | FY2027 | 1 |

---

### 3. Factless Fact Table

A **Factless Fact table** is a fact table that contains **only foreign keys** and **no numeric measures**. It records either (a) that an event occurred (event tracking) or (b) valid combinations/coverage conditions (coverage tables). You analyze it by counting rows (`COUNTROWS`).

**Example 1: `FactStudentAttendance` (Event Tracking — Student Attended Class)**

| AttendanceDateKey | StudentKey | CourseKey | InstructorKey | RoomKey |
| --- | --- | --- | --- | --- |
| 20261201 | 8001 | 101 | 14 | 302 |
| 20261201 | 8002 | 101 | 14 | 302 |
| 20261201 | 8005 | 204 | 19 | 105 |

**Example 2: `FactPromotionCoverage` (Coverage Table — Which Products Were on Promotion, Even If 0 Sold)**

| PromoStartDateKey | PromotionKey | ProductKey | StoreKey |
| --- | --- | --- | --- |
| 20261201 | 70 | 501 | 12 |
| 20261201 | 70 | 504 | 12 |
| 20261201 | 70 | 509 | 15 |

**Example 3: `FactHospitalAdmission` (Event Tracking — Patient Admissions/Transfers)**

| EventDateKey | PatientKey | DoctorKey | DepartmentKey | EventTypeKey |
| --- | --- | --- | --- | --- |
| 20261201 | 4410 | 92 | 4 | 1 |
| 20261202 | 4410 | 95 | 7 | 2 |
| 20261202 | 4488 | 92 | 4 | 1 |

---

### 4. Junk Dimension

A **Junk Dimension** combines multiple unrelated, low-cardinality flags, boolean indicators, and status codes into a single compact dimension table. This prevents cluttering the fact table with dozens of tiny text/flag columns or creating dozens of tiny 2-row dimension tables.

**Example 1: `DimOrderFlags` (E-Commerce Transaction Flags)**

| OrderFlagsKey *(PK)* | PaymentMethod | IsGiftWrapped | DeliverySpeed | PromoApplied |
| --- | --- | --- | --- | --- |
| 1 | Credit Card | No | Standard | No |
| 2 | Credit Card | Yes | Express | Yes |
| 3 | Cash on Delivery | No | Standard | Yes |

**Example 2: `DimInsuranceClaimIndicators` (Claim Processing Flags)**

| ClaimIndicatorKey *(PK)* | IsFraudFlagged | PoliceReportFiled | IsInNetwork | SubrogationEligible |
| --- | --- | --- | --- | --- |
| 1 | No | Yes | Yes | No |
| 2 | Yes | Yes | No | Yes |
| 3 | No | No | Yes | No |

**Example 3: `DimCallDisposition` (Call Center Interaction Flags)**

| CallDispositionKey *(PK)* | CallDirection | WasEscalated | SurveyCompleted | FirstCallResolution |
| --- | --- | --- | --- | --- |
| 1 | Inbound | No | Yes | Yes |
| 2 | Inbound | Yes | No | No |
| 3 | Outbound | No | No | Yes |

---

### 5. Degenerate Dimension

A **Degenerate Dimension** is a dimension attribute (typically an operational transaction identifier like an invoice number, order number, or ticket ID) stored **directly inside the fact table** without its own separate dimension table, because all other descriptive attributes have already been extracted into proper dimensions.

**Example 1: `FactOrderLines` (`OrderNumber` Stored Directly in Fact)**

| OrderDateKey | CustomerKey | ProductKey | OrderNumber *(Degenerate Dim)* | Quantity | LineAmount |
| --- | --- | --- | --- | --- | --- |
| 20261201 | 1042 | 501 | `SO-2026-8812` | 2 | 100.00 |
| 20261201 | 1042 | 504 | `SO-2026-8812` | 1 | 240.00 |
| 20261202 | 1089 | 509 | `SO-2026-8819` | 3 | 30.00 |

**Example 2: `FactSupportTickets` (`TicketNumber` Stored Directly in Fact)**

| CreatedDateKey | AgentKey | PriorityKey | TicketNumber *(Degenerate Dim)* | ResolutionMinutes |
| --- | --- | --- | --- | --- |
| 20261201 | 31 | 1 | `INC-004912` | 45 |
| 20261201 | 34 | 2 | `INC-004913` | 120 |
| 20261202 | 31 | 1 | `INC-004920` | 30 |

**Example 3: `FactFlightBookings` (`PNRBookingCode` Stored Directly in Fact)**

| FlightDateKey | PassengerKey | RouteKey | PNRBookingCode *(Degenerate Dim)* | TicketFareUSD |
| --- | --- | --- | --- | --- |
| 20261210 | 7712 | 19 | `XK92PL` | 480.00 |
| 20261210 | 7713 | 19 | `XK92PL` | 480.00 |
| 20261211 | 7790 | 24 | `M4TR88` | 610.00 |

---

### 6. Bridge Table (Many-to-Many Helper Table)

A **Bridge table** resolves a **many-to-many (`*:*`) relationship** between a fact table and a dimension table (for example, one bank account owned by multiple customers, or one sales order credited to multiple sales reps), often including a weighting factor to prevent double-counting.

**Example 1: `BridgeAccountCustomer` (Joint Bank Accounts)**

| AccountGroupKey | CustomerKey | OwnershipWeight |
| --- | --- | --- |
| 500 | 1042 | 0.50 |
| 500 | 1043 | 0.50 |
| 501 | 1089 | 1.00 |

**Example 2: `BridgePatientDiagnosis` (Multiple Diagnoses per Hospital Visit)**

| DiagnosisGroupKey | DiagnosisKey | IsPrimaryDiagnosis |
| --- | --- | --- |
| 900 | 301 | 1 |
| 900 | 412 | 0 |
| 901 | 301 | 1 |

**Example 3: `BridgeSalesTeamCredit` (Split Commission Across Sales Reps)**

| SalesTeamGroupKey | SalesRepKey | CommissionSplitPct |
| --- | --- | --- |
| 210 | 11 | 0.60 |
| 210 | 18 | 0.40 |
| 211 | 11 | 1.00 |

---

### 7. Outrigger / Mini-Dimension & Conformed Dimension

* **Conformed Dimension:** A dimension shared identically across multiple fact tables so metrics can be drilled across business processes (e.g., the exact same `DimDate` or `DimCustomer` linked to both `FactSales` and `FactReturns`).
* **Mini-Dimension:** Separates rapidly changing attributes (like customer age band or credit score band) out of a massive dimension into a smaller standalone dimension so the main dimension doesn't bloat with Type 2 SCD rows.

**Example 1: `DimCustomerDemographics` (Mini-Dimension for Fast-Changing Attributes)**

| DemographicsKey *(PK)* | AgeBand | IncomeBracket | CreditScoreTier |
| --- | --- | --- | --- |
| 1 | 25–34 | $50k–$75k | Good |
| 2 | 35–44 | $75k–$100k | Very Good |
| 3 | 35–44 | $100k+ | Excellent |

**Example 2: `DimGeography` (Outrigger Dimension Referenced by `DimStore` or `DimCustomer`)**

| GeographyKey *(PK)* | City | Province | Country | PostalCode |
| --- | --- | --- | --- | --- |
| 10 | Colombo | Western | Sri Lanka | 00300 |
| 11 | Kandy | Central | Sri Lanka | 20000 |
| 12 | Singapore | Central | Singapore | 018956 |

**Example 3: `DimCurrency` (Conformed Dimension Shared Across `FactSales` and `FactExpenses`)**

| CurrencyKey *(PK)* | CurrencyCode | CurrencyName | Symbol |
| --- | --- | --- | --- |
| 1 | USD | US Dollar | $ |
| 2 | LKR | Sri Lankan Rupee | Rs |
| 3 | SGD | Singapore Dollar | S$ |

---

### Quick Cheat Sheet for DP-600

| Table Type | Contains Numeric Measures? | Contains Foreign Keys? | Primary Purpose |
| --- | --- | --- | --- |
| **Fact** | Yes | Yes | Stores business measurements (`Quantity`, `SalesAmount`) at a specific grain. |
| **Dimension** | Rarely (only descriptive/static attributes) | No (except outriggers) | Filters, groups, and labels facts (`DimCustomer`, `DimDate`). |
| **Factless Fact** | **No** | Yes | Tracks event occurrences (`Attendance`) or coverage (`Promotions`). |
| **Junk Dimension** | No | No | Consolidates low-cardinality flags/booleans into one small dimension. |
| **Degenerate Dimension** | No | No (lives *inside* Fact) | Operational ID (`OrderNumber`, `InvoiceID`) kept directly on the fact table. |
| **Bridge Table** | Optional weighting factor | Yes (2 FKs) | Resolves many-to-many (`*:*`) relationships between facts and dimensions. |


