# Online Shopping ER Diagram

```mermaid
erDiagram
 Customers ||--o{ Customer_Addresses : has
 Customers ||--o{ Orders : places
 Customer_Addresses ||--o{ Orders : used_for
 Categories ||--o{ Products : contains
 Orders ||--|{ Order_Items : includes
 Products ||--o{ Order_Items : included_in
 Customers {
  INT CustomerID PK
  VARCHAR FirstName
  VARCHAR LastName
  VARCHAR Email
 }
 Customer_Addresses {
  INT AddressID PK
  INT CustomerID FK
  VARCHAR AddressLine1
  VARCHAR City
  VARCHAR Postcode
 }
 Categories {
  INT CategoryID PK
  VARCHAR CategoryName
 }
 Products {
  INT ProductID PK
  INT CategoryID FK
  VARCHAR ProductName
  DECIMAL Price
 }
 Orders {
  INT OrderID PK
  INT CustomerID FK
  INT AddressID FK
  DATETIME OrderDate
  VARCHAR Status
 }
 Order_Items {
  INT OrderID PK,FK
  INT ProductID PK,FK
  INT Quantity
  DECIMAL UnitPrice
 }
```

PK = primary key, FK = foreign key. Order_Items has a composite primary key (OrderID, ProductID). Orders has a composite foreign key (AddressID, CustomerID), ensuring that the order's saved address belongs to its customer.
