# Online Shopping Database Design and Normalisation

## Task 1: Entities and attributes

| Table | Attributes | Primary key | Foreign keys |
|---|---|---|---|
| Customers | CustomerID, FirstName, LastName, Email | CustomerID | None |
| Customer_Addresses | AddressID, CustomerID, AddressLine1, City, Postcode | AddressID | CustomerID |
| Categories | CategoryID, CategoryName | CategoryID | None |
| Products | ProductID, CategoryID, ProductName, Price | ProductID | CategoryID |
| Orders | OrderID, CustomerID, AddressID, OrderDate, Status | OrderID | CustomerID, (AddressID, CustomerID) |
| Order_Items | OrderID, ProductID, Quantity, UnitPrice | (OrderID, ProductID) | OrderID, ProductID |

## Task 2: Relationships

Customers to Orders: one-to-many. Customers to Customer_Addresses: one-to-many. Customer_Addresses to Orders: one-to-many. Categories to Products: one-to-many. Orders to Order_Items: one-to-many. Products to Order_Items: one-to-many. See ER_Diagram.md.

## Task 3: First Normal Form (1NF)

The exercise did not supply an original dataset, so these are **illustrative** records.

Unnormalised example:

| OrderID | CustomerName | Products | Quantities |
|---|---|---|---|
| 101 | John Smith | Laptop, Mouse | 1, 2 |

The Products and Quantities fields contain repeating values. Convert them into separate rows:

| OrderID | CustomerName | ProductID | ProductName | Quantity |
|---|---|---|---|---|
| 101 | John Smith | 1 | Laptop | 1 |
| 101 | John Smith | 2 | Mouse | 2 |

Each field now holds one value. In this simplified example, (OrderID, ProductID) uniquely identifies each row. This achieves 1NF, but there are still partial dependencies.

## Task 4: Second Normal Form (2NF)

The 1NF table has a composite key (OrderID, ProductID). CustomerName depends on OrderID alone; ProductName depends on ProductID alone. These are partial dependencies because the attributes do not depend on the whole composite key.

To remove them:

- Customers stores customer details, identified by CustomerID.
- Orders stores OrderID and CustomerID, along with order-specific details.
- Products stores ProductID and ProductName, along with catalogue price and category.
- Order_Items stores OrderID, ProductID, Quantity and UnitPrice.

In Order_Items, Quantity and UnitPrice depend on the full key (OrderID, ProductID). Other tables use single-column primary keys, so there are no partial dependencies on composite keys. The design satisfies 1NF and 2NF under these assumptions.

UnitPrice is the price charged for a particular item on a particular order, whereas Products.Price is the current catalogue price.

## Assumptions and limitations

- Each product belongs to one category.
- Each saved address belongs to one customer; a shared-address design would need a separate junction table.
- A product can occur once per order, with Quantity representing multiple units.
- The SQL uses SQL Server syntax. Writing the SQL file does not create tables until the script is executed against a database.
