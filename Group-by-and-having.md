CREATE TABLE Sales ( order_id INT PRIMARY KEY, item_name VARCHAR(100), order_amount DECIMAL(10, 2), order_date DATE );

INSERT INTO Sales (order_id, item_name, order_amount, order_date) VALUES (1, 'Laptop', 1500.00, '2024-10-01'), (2, 'Headphones', 75.00, '2024-10-02'), (3, 'Webcam', 60.00, '2024-10-03'), (4, 'Microphone', 80.00, '2024-10-04'), (5, 'Desk Chair', 300.00, '2024-10-05');

SELECT * FROM Sales;
![1000113860](https://github.com/user-attachments/assets/71dd799c-b0d3-401f-bef2-18c8d28a53c5)
