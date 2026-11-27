# Quest 3: 10 SQL Business Questions

This folder contains 10 SQL queries answering key business questions on a sample retail store database (`customers`, `products`, `orders`, and `order_items`), tested in SQLite along with explanations for each query.

---

## Database Schema & Sample Data

```sql
CREATE TABLE customers (
  customer_id INT PRIMARY KEY,
  full_name TEXT,
  signup_date DATE,
  city TEXT
);

CREATE TABLE products (
  product_id INT PRIMARY KEY,
  product_name TEXT,
  category TEXT,
  unit_price DECIMAL(10,2)
);

CREATE TABLE orders (
  order_id INT PRIMARY KEY,
  customer_id INT,
  order_date DATE,
  status TEXT
);

CREATE TABLE order_items (
  order_item_id INT PRIMARY KEY,
  order_id INT,
  product_id INT,
  quantity INT,
  unit_price DECIMAL(10,2)
);

INSERT INTO customers VALUES
(1, 'Arafat Rahman', '2026-07-10', 'Dhaka'),
(2, 'Nusrat Jahan', '2026-08-02', 'Chattogram'),
(3, 'Tanvir Ahmed', '2026-08-15', 'Dhaka'),
(4, 'Sadia Islam', '2026-09-01', 'Sylhet'),
(5, 'Mehedi Hasan', '2026-10-05', 'Rajshahi');

INSERT INTO products VALUES
(101, 'Wireless Mouse', 'Electronics', 25.00),
(102, 'Mechanical Keyboard', 'Electronics', 75.00),
(103, 'Laptop Stand', 'Accessories', 30.00),
(104, 'USB-C Hub', 'Accessories', 40.00),
(105, 'Webcam HD', 'Electronics', 55.00);

INSERT INTO orders VALUES
(1001, 1, '2026-08-10', 'completed'),
(1002, 2, '2026-09-12', 'completed'),
(1003, 1, '2026-10-15', 'completed'),
(1004, 3, '2026-10-20', 'cancelled'),
(1005, 4, '2026-11-05', 'completed'),
(1006, 2, '2026-11-18', 'completed'),
(1007, 1, '2026-11-22', 'refunded');

INSERT INTO order_items VALUES
(1, 1001, 101, 2, 25.00),
(2, 1002, 102, 1, 75.00),
(3, 1003, 103, 2, 30.00),
(4, 1004, 104, 1, 40.00),
(5, 1005, 101, 3, 25.00),
(6, 1006, 102, 1, 75.00),
(7, 1006, 103, 1, 30.00),
(8, 1007, 104, 1, 40.00);
