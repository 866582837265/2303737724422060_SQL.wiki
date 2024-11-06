CREATE TABLE divisions ( dept_id INT PRIMARY KEY, dept_name VARCHAR(50) NOT NULL, established_date DATE, location VARCHAR(50) );

CREATE TABLE staff ( emp_id INT PRIMARY KEY, emp_name VARCHAR(30) NOT NULL, role VARCHAR(20) DEFAULT 'unassigned', dept_id INT, FOREIGN KEY (dept_id) REFERENCES divisions(dept_id) );

INSERT INTO divisions (dept_id, dept_name, established_date, location) VALUES (1, 'Sales', '2019-02-10', 'Chicago'), (2, 'Customer Support', '2020-05-20', 'San Francisco');

INSERT INTO staff (emp_id, emp_name, role, dept_id) VALUES (1, 'David', 'Sales Executive', 1), (2, 'Eva', 'Support Specialist', 2), (3, 'Frank', 'Sales Analyst', 1);

SELECT * FROM divisions;

SELECT * FROM staff;
