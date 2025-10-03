-- Create Orders Table 
CREATE TABLE Orders(
    order_id INT PRIMARY KEY,
    order_date DATE,
    amount DECIMAL(10,2),
    customer_id INT
);

-- Insert Records
INSERT INTO Orders (order_id, order_date, amount, customer_id)
VALUES
(102, '2023-05-01', 500.00, 1),
(101, '2023-05-10', 750.00, 2),
(103, '2023-06-01', 250.00, 3),
(105, '2023-07-15', 600.00, 1),
(106, '2023-08-20', 900.00, 4);

-- View Orders
SELECT * FROM Orders;

-- Inner Join
SELECT * 
FROM Customer 
INNER JOIN Orders
ON Customer.customer_id = Orders.customer_id;

-- Left Join
SELECT * 
FROM Customer
LEFT JOIN Orders
ON Customer.customer_id = Orders.customer_id;

-- Right Join
SELECT * 
FROM Customer
RIGHT JOIN Orders
ON Customer.customer_id = Orders.customer_id;

-- Full Outer Join
SELECT * 
FROM Customer 
FULL OUTER JOIN Orders
ON Customer.customer_id = Orders.customer_id;

-- Update Statement
UPDATE Orders 
SET amount = 100.00
WHERE customer_id = 3;
