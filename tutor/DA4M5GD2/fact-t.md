## 2.8 - Step 5: Create FACTOrderItem

**File: Day 2 - Building Superstore DW manually/Step 5 - Create and populate FACTs table.txt**

- The Task 5 file says FACTOrderItem "has been created for you", but nothing in the zip creates it (Step 4 drops it). Create it now on your screen and paste this into the chat:

```sql
DROP TABLE IF EXISTS FACTOrderItem
GO
CREATE TABLE FACTOrderItem(
  Fact_SK      BIGINT       NOT NULL IDENTITY(1,1) PRIMARY KEY,
  Row_Id       INT          NOT NULL,
  Order_Id     CHAR(14)     NOT NULL,
  Customer_SK  BIGINT       NOT NULL FOREIGN KEY REFERENCES dimCustomer(Customer_SK),
  Product_SK   BIGINT       NOT NULL FOREIGN KEY REFERENCES dimProduct(Product_SK),
  ShipMode_SK  BIGINT       NOT NULL FOREIGN KEY REFERENCES dimShipMode(ShipMode_SK),
  Geog_SK      BIGINT       NOT NULL FOREIGN KEY REFERENCES dimGeog(Geog_SK),
  OrderDate_SK BIGINT       NOT NULL FOREIGN KEY REFERENCES dimDate(Date_SK),
  ShipDate     DATE         NOT NULL,
  Sales        FLOAT        NOT NULL,
  Qty          INT          NOT NULL,
  Discount     DECIMAL(3,2) NOT NULL,
  Profit       FLOAT        NOT NULL
)
GO
```

- Grain: one row per **order line** (like a line on a receipt). 5,010 orders, 9,994 lines
- Every dim joins straight to the fact: a star
- `ShipDate` stays a plain date; only the order date gets a key into dimDate
