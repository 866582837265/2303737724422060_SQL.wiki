CREATE TABLE staff ( employee_id INT PRIMARY KEY, employee_name VARCHAR(30) NOT NULL, position VARCHAR(20) DEFAULT 'unassigned', salary INT, tax_id VARCHAR(10) UNIQUE );

INSERT INTO staff (employee_id, employee_name, position, salary, tax_id) VALUES (1, 'Arjun', 'Manager', 120000, 'ABC12345X'), (2, 'Nina', 'Team Lead', 115000, 'DEF67890Y'), (3, 'Rohit', 'Developer', 95000, 'GHI12345Z');

SELECT * FROM staff;

