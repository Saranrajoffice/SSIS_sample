# ERP Finance ETL (SSIS) – End-to-End Interview-Ready Sample

This document gives a complete **end-to-end ERP Finance ETL workflow** with realistic examples of:
- SQL Server source and warehouse tables
- Staging tables
- Sample CSV/Excel input files
- Sample API payloads (request/response)
- Validation, transformation, reconciliation, and audit patterns

---

## 1) End-to-End Flow (High-Level)

1. Extract from ERP DB, CSV/Excel, and API.
2. Land raw data into staging tables (`Stg_*`).
3. Validate business rules (null, duplicate, tax code, date, currency).
4. Transform and standardize (FX conversion, tax calc, GL/account mapping, fiscal period).
5. Merge/enrich with master data.
6. Load warehouse dimensions/facts (`Dim_*`, `Fact_*`).
7. Run reconciliation checks with source totals.
8. Log errors, audit metrics, and ETL run status.
9. Schedule jobs and incremental loads.
10. Publish for SSRS/Power BI.

---

## 2) Example Project Folder Structure

```text
ERP_Finance_ETL/
  SQL/
    01_source_tables.sql
    02_staging_tables.sql
    03_warehouse_tables.sql
    04_control_audit_error_tables.sql
    05_sample_queries.sql
  Files/
    Vendor_Invoice_2026-04-15.csv
    Customer_Master.xlsx
    Exchange_Rates.xlsx
  API/
    einvoice_request.json
    einvoice_response.json
    gst_summary_response.json
  SSIS/
    PKG_Extract_ERP.dtsx
    PKG_Extract_Files.dtsx
    PKG_Extract_API.dtsx
    PKG_Validate_Transform_Load.dtsx
    PKG_Reconciliation.dtsx
```

---

## 3) Source Database Tables (ERP)

### 3.1 Invoice Transactions

```sql
CREATE TABLE dbo.ERP_Invoice_Transactions (
    InvoiceNo            VARCHAR(30)  NOT NULL,
    InvoiceLineNo        INT          NOT NULL,
    CustomerCode         VARCHAR(20)  NOT NULL,
    ItemCode             VARCHAR(30)  NOT NULL,
    InvoiceDate          DATE         NOT NULL,
    PostingDate          DATE         NOT NULL,
    CurrencyCode         VARCHAR(3)   NOT NULL,
    InvoiceAmount        DECIMAL(18,2) NOT NULL,
    TaxCode              VARCHAR(10)  NULL,
    TaxPercent           DECIMAL(5,2) NULL,
    SourceSystem         VARCHAR(20)  NOT NULL,
    LastModifiedDate     DATETIME2    NOT NULL,
    CONSTRAINT PK_ERP_Invoice PRIMARY KEY (InvoiceNo, InvoiceLineNo)
);
```

### 3.2 GL Postings

```sql
CREATE TABLE dbo.ERP_GL_Postings (
    JournalNo            VARCHAR(30)  NOT NULL,
    JournalLineNo        INT          NOT NULL,
    PostingDate          DATE         NOT NULL,
    AccountCode          VARCHAR(20)  NOT NULL,
    DebitAmount          DECIMAL(18,2) NOT NULL,
    CreditAmount         DECIMAL(18,2) NOT NULL,
    CurrencyCode         VARCHAR(3)   NOT NULL,
    CostCenter           VARCHAR(20)  NULL,
    LastModifiedDate     DATETIME2    NOT NULL,
    CONSTRAINT PK_ERP_GL PRIMARY KEY (JournalNo, JournalLineNo)
);
```

---

## 4) Staging Tables

```sql
CREATE TABLE dbo.Stg_CustomerInvoice (
    BatchID              BIGINT       NOT NULL,
    SourceFileName       VARCHAR(260) NULL,
    InvoiceNo            VARCHAR(30)  NULL,
    InvoiceLineNo        INT          NULL,
    CustomerCode         VARCHAR(20)  NULL,
    ItemCode             VARCHAR(30)  NULL,
    InvoiceDate          VARCHAR(30)  NULL,
    PostingDate          VARCHAR(30)  NULL,
    CurrencyCode         VARCHAR(10)  NULL,
    InvoiceAmount        VARCHAR(30)  NULL,
    TaxCode              VARCHAR(10)  NULL,
    TaxPercent           VARCHAR(30)  NULL,
    LoadDtm              DATETIME2    NOT NULL DEFAULT SYSUTCDATETIME()
);

CREATE TABLE dbo.Stg_EInvoice (
    BatchID              BIGINT       NOT NULL,
    IRN                  VARCHAR(100) NULL,
    InvoiceNo            VARCHAR(30)  NULL,
    AckNo                VARCHAR(30)  NULL,
    AckDate              VARCHAR(40)  NULL,
    Status               VARCHAR(20)  NULL,
    JsonPayload          NVARCHAR(MAX) NULL,
    LoadDtm              DATETIME2    NOT NULL DEFAULT SYSUTCDATETIME()
);
```

---

## 5) Warehouse Tables

```sql
CREATE TABLE dbo.Dim_Customer (
    CustomerKey          INT IDENTITY(1,1) PRIMARY KEY,
    CustomerCode         VARCHAR(20) NOT NULL UNIQUE,
    CustomerName         VARCHAR(200) NOT NULL,
    CustomerType         VARCHAR(30) NULL,
    CustomerCurrency     VARCHAR(3)  NULL,
    IsActive             BIT NOT NULL DEFAULT 1
);

CREATE TABLE dbo.Dim_Account (
    AccountKey           INT IDENTITY(1,1) PRIMARY KEY,
    SourceAccountCode    VARCHAR(20) NOT NULL,
    StandardAccountCode  VARCHAR(20) NOT NULL,
    AccountName          VARCHAR(200) NOT NULL
);

CREATE TABLE dbo.Fact_Invoice (
    InvoiceFactKey       BIGINT IDENTITY(1,1) PRIMARY KEY,
    BatchID              BIGINT NOT NULL,
    InvoiceNo            VARCHAR(30) NOT NULL,
    InvoiceLineNo        INT NOT NULL,
    CustomerKey          INT NOT NULL,
    ItemCode             VARCHAR(30) NOT NULL,
    PostingDate          DATE NOT NULL,
    FiscalPeriod         VARCHAR(10) NOT NULL,
    CurrencyCode         VARCHAR(3) NOT NULL,
    InvoiceAmount        DECIMAL(18,2) NOT NULL,
    ExchangeRate         DECIMAL(18,6) NOT NULL,
    BaseAmount           DECIMAL(18,2) NOT NULL,
    TaxCode              VARCHAR(10) NULL,
    TaxAmount            DECIMAL(18,2) NULL,
    LoadDtm              DATETIME2 NOT NULL DEFAULT SYSUTCDATETIME()
);
```

---

## 6) Example Input Files

### 6.1 CSV – `Vendor_Invoice_2026-04-15.csv`

```csv
InvoiceNo,InvoiceLineNo,CustomerCode,ItemCode,InvoiceDate,PostingDate,CurrencyCode,InvoiceAmount,TaxCode,TaxPercent
INV-1001,1,CUST001,ITEM001,2026-04-15,2026-04-15,USD,1200.00,GST18,18
INV-1001,2,CUST001,ITEM002,2026-04-15,2026-04-15,USD,800.00,GST18,18
INV-1002,1,CUST002,ITEM010,2026-04-15,2026-04-15,INR,5000.00,GST12,12
INV-1003,1,,ITEM011,2026-04-15,2026-04-15,EUR,450.00,GST18,18
```

### 6.2 Excel – `Customer_Master.xlsx` (Sheet: `Customers`)

| CustomerCode | CustomerName      | CustomerType | CustomerCurrency | GSTIN             | IsActive |
|--------------|-------------------|--------------|------------------|-------------------|---------:|
| CUST001      | Acme Retail Ltd   | Retail       | USD              | 29ABCDE1234F1Z5   | 1 |
| CUST002      | Bright Foods Pvt  | Wholesale    | INR              | 27AAACB5678K1Z2   | 1 |

### 6.3 Excel – `Exchange_Rates.xlsx` (Sheet: `Rates`)

| RateDate    | FromCurrency | ToCurrency | ExchangeRate |
|-------------|--------------|------------|--------------|
| 2026-04-15  | USD          | INR        | 83.250000 |
| 2026-04-15  | EUR          | INR        | 90.100000 |
| 2026-04-15  | INR          | INR        | 1.000000 |

---

## 7) API Files (E-Invoice / GST)

### 7.1 Request – `einvoice_request.json`

```json
{
  "fromDate": "2026-04-15",
  "toDate": "2026-04-15",
  "gstin": "29ABCDE1234F1Z5",
  "page": 1,
  "pageSize": 100
}
```

### 7.2 Response – `einvoice_response.json`

```json
{
  "status": "SUCCESS",
  "count": 2,
  "data": [
    {
      "irn": "c6f4a2...",
      "invoiceNo": "INV-1001",
      "ackNo": "112233445566",
      "ackDate": "2026-04-15T09:45:21Z",
      "invoiceValue": 2360.00,
      "gstAmount": 360.00,
      "einvStatus": "ACTIVE"
    },
    {
      "irn": "d8e2b1...",
      "invoiceNo": "INV-1002",
      "ackNo": "112233445567",
      "ackDate": "2026-04-15T10:14:07Z",
      "invoiceValue": 5600.00,
      "gstAmount": 600.00,
      "einvStatus": "ACTIVE"
    }
  ]
}
```

### 7.3 GST Summary Response – `gst_summary_response.json`

```json
{
  "gstin": "29ABCDE1234F1Z5",
  "period": "042026",
  "outwardTaxableValue": 7000.00,
  "igst": 0.00,
  "cgst": 480.00,
  "sgst": 480.00,
  "totalTax": 960.00
}
```

---

## 8) SSIS Package-by-Package Steps

### Package 1: `PKG_Extract_ERP`
- OLE DB Source -> query ERP invoices/gl by `LastModifiedDate > @LastRunDate`.
- Load to `Stg_CustomerInvoice`, `Stg_GLTransactions` with BatchID.

### Package 2: `PKG_Extract_Files`
- Flat File Source for CSV files.
- Excel Source for customer and FX sheets.
- Land raw rows to staging tables with source file name.

### Package 3: `PKG_Extract_API`
- Script Task calls REST endpoints.
- Store raw JSON in `Stg_EInvoice` and parsed output in normalized staging tables.

### Package 4: `PKG_Validate_Transform_Load`
- Data Conversion: cast dates/amounts.
- Conditional Split for null checks.
- Lookup for tax/account/customer validation.
- Derived Column for tax and base currency amounts.
- OLE DB Destination to `Fact_Invoice`, `Fact_GLTransaction` and error tables.

### Package 5: `PKG_Reconciliation`
- Compare ERP and DWH totals.
- Insert pass/fail checks into recon audit table.

---

## 9) Validation Rules (Sample)

```sql
-- Null checks
SELECT *
FROM dbo.Stg_CustomerInvoice
WHERE InvoiceNo IS NULL
   OR CustomerCode IS NULL
   OR PostingDate IS NULL;

-- Duplicate within current batch
SELECT InvoiceNo, InvoiceLineNo, COUNT(*) AS Cnt
FROM dbo.Stg_CustomerInvoice
WHERE BatchID = @BatchID
GROUP BY InvoiceNo, InvoiceLineNo
HAVING COUNT(*) > 1;

-- Tax code validation
SELECT s.*
FROM dbo.Stg_CustomerInvoice s
LEFT JOIN dbo.Tax_Master t ON s.TaxCode = t.TaxCode
WHERE t.TaxCode IS NULL;
```

---

## 10) Transformation Examples

```sql
-- Currency conversion + tax amount
SELECT
    s.InvoiceNo,
    TRY_CONVERT(date, s.PostingDate) AS PostingDate,
    s.CurrencyCode,
    TRY_CONVERT(decimal(18,2), s.InvoiceAmount) AS InvoiceAmount,
    r.ExchangeRate,
    TRY_CONVERT(decimal(18,2), s.InvoiceAmount) * r.ExchangeRate AS BaseAmount,
    TRY_CONVERT(decimal(18,2), s.InvoiceAmount)
      * TRY_CONVERT(decimal(5,2), s.TaxPercent) / 100.0 AS TaxAmount
FROM dbo.Stg_CustomerInvoice s
JOIN dbo.Dim_ExchangeRate r
  ON r.RateDate = TRY_CONVERT(date, s.PostingDate)
 AND r.FromCurrency = s.CurrencyCode
 AND r.ToCurrency = 'INR';
```

---

## 11) Reconciliation Queries

```sql
-- Source vs warehouse invoice totals by day
SELECT PostingDate, SUM(InvoiceAmount) AS SourceTotal
FROM dbo.ERP_Invoice_Transactions
GROUP BY PostingDate;

SELECT PostingDate, SUM(InvoiceAmount) AS WarehouseTotal
FROM dbo.Fact_Invoice
GROUP BY PostingDate;

-- Debit/Credit balance check
SELECT PostingDate,
       SUM(DebitAmount)  AS TotalDebit,
       SUM(CreditAmount) AS TotalCredit,
       SUM(DebitAmount) - SUM(CreditAmount) AS Diff
FROM dbo.Fact_GLTransaction
GROUP BY PostingDate;
```

---

## 12) Audit & Error Tables (Minimal)

```sql
CREATE TABLE dbo.ETL_Audit_Header (
    AuditID              BIGINT IDENTITY(1,1) PRIMARY KEY,
    BatchID              BIGINT NOT NULL,
    PackageName          VARCHAR(200) NOT NULL,
    StartDtm             DATETIME2 NOT NULL,
    EndDtm               DATETIME2 NULL,
    Status               VARCHAR(20) NOT NULL,
    TotalRows            INT NULL,
    SuccessRows          INT NULL,
    FailedRows           INT NULL,
    ErrorMessage         NVARCHAR(2000) NULL
);

CREATE TABLE dbo.ETL_Error_Log (
    ErrorID              BIGINT IDENTITY(1,1) PRIMARY KEY,
    BatchID              BIGINT NOT NULL,
    PackageName          VARCHAR(200) NOT NULL,
    SourceName           VARCHAR(200) NULL,
    FailedColumn         VARCHAR(200) NULL,
    ErrorMessage         NVARCHAR(2000) NOT NULL,
    ErrorDtm             DATETIME2 NOT NULL DEFAULT SYSUTCDATETIME(),
    RawPayload           NVARCHAR(MAX) NULL
);
```

---

## 13) Job Scheduling (SQL Agent Example)

- `JOB_FIN_01_EXTRACT` – Daily 01:00 UTC
- `JOB_FIN_02_VALIDATE_TRANSFORM_LOAD` – Daily 01:30 UTC
- `JOB_FIN_03_GST_API_PULL` – Every 2 hours
- `JOB_FIN_04_RECON` – Daily 03:00 UTC
- `JOB_FIN_05_REPORT_REFRESH` – Daily 03:30 UTC

Dependencies:
1. Extract must succeed before transform/load.
2. Transform/load must succeed before reconciliation.
3. Reconciliation status controls report refresh notification.

---

## 14) Interview-Ready Production Issues + Fix

1. Duplicate invoice loads -> enforced natural key + batch dedupe in staging.
2. API timeout -> retry (3 attempts), backoff, raw response logging.
3. Currency rate missing -> default reject path and alert.
4. Deadlock during load -> partition loads + smaller commit size.
5. Data truncation -> explicit data conversion and column-length profiling.

---

## 15) One-Minute Interview Pitch

"I built an SSIS-based ERP Finance ETL that ingests invoice, GL, tax, payment, and compliance data from SQL databases, CSV/Excel files, and GST/E-Invoice APIs. I designed a staging-first architecture, implemented finance-grade validations, transformed data with FX/tax/accounting rules, loaded dimensional warehouse facts, and ran automated reconciliations. I also implemented audit/error logging, incremental loads, and SQL Agent scheduling to support month-end close and Power BI/SSRS reporting with reliable financial controls."
