## Overview: 
- The Pharmacy Management System is built to handle medicine details and stock records. It enable pharmacies to maintain accurate information about medicines, track stock level and prevent the use of expired drugs .By keeping medicine master data separate from stocks information and more reliable auditing and reporting. 
---
## Business Rules:
- Each medicine must have a unique medicine id and should not be duplicate by name and manufacture.
- A Medicine can have multiple stock entries based on different batches.
- Expired medicines should not be allowed for sales or distribution.
---
## Database Scheme
- The following tables are used  to manage medicine and stock.
---
### MEDICINE

| Field Name     | Data Type       | Description |
|---------------|-----------------|-------------|
| MEDICINE_ID   | NUMBER (PK)     | Unique identifier for each medicine |
| MEDICINE_NAME | VARCHAR2(100)   | Name of the medicine |
| CATEGORY      | VARCHAR2(50)    | Medicine category (Tablet, Syrup, etc.) |
| MANUFACTURER | VARCHAR2(100)   | Manufacturer of the medicine |
| PRICE         | NUMBER(10,2)    | Price per unit |
| EXPIRY_DATE   | DATE            | Expiry date of the medicine |
| CREATED_DATE  | DATE            | Record creation date |


### MEDICINE_STOCK

| Field Name          | Data Type       | Description |
|--------------------|-----------------|-------------|
| STOCK_ID           | NUMBER (PK)     | Unique stock record ID |
| MEDICINE_ID        | NUMBER (FK)     | References MEDICINE.MEDICINE_ID |
| BATCH_NO           | VARCHAR2(50)    | Batch number |
| QUANTITY_AVAILABLE | NUMBER          | Available quantity |
| SUPPLIER_NAME      | VARCHAR2(100)   | Supplier name |
| PURCHASE_DATE      | DATE            | Date of purchase |
| LAST_UPDATED       | DATE            | Last updated date |
---
## Sample Data

### MEDICINE

| MEDICINE_ID | MEDICINE_NAME | CATEGORY | MANUFACTURER | PRICE | EXPIRY_DATE | CREATED_DATE |
|------------|---------------|----------|--------------|-------|-------------|--------------|
| 101 | Paracetamol | Tablet | ABC Pharma | 25.50 | 15-DEC-2026 | 01-JAN-2025 |
| 102 | Cough Syrup | Syrup | XYZ Labs | 75.00 | 10-AUG-2025 | 01-JAN-2025 |

---

### MEDICINE_STOCK

| STOCK_ID | MEDICINE_ID | BATCH_NO | QUANTITY_AVAILABLE | SUPPLIER_NAME | PURCHASE_DATE | LAST_UPDATED |
|---------|-------------|----------|-------------------|---------------|---------------|--------------|
| 1001 | 101 | BATCH-P101 | 500 | MedSupply Pvt Ltd | 05-JAN-2025 | 10-JAN-2025 |
| 1002 | 102 | BATCH-C102 | 200 | HealthCare Distributors | 06-JAN-2025 | 12-JAN-2025 |