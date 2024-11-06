CREATE TABLE Teams ( TeamID INT PRIMARY KEY, TeamName VARCHAR(50) );

CREATE TABLE Members ( MemberID INT PRIMARY KEY, MemberName VARCHAR(50), TeamID INT, FOREIGN KEY (TeamID) REFERENCES Teams(TeamID) ); INSERT INTO Teams (TeamID, TeamName) VALUES (1, 'Design'), (2, 'Development'), (3, 'Sales'); INSERT INTO Members (MemberID, MemberName, TeamID) VALUES (1, 'Ravi', 1), (2, 'Anjali', 2), (3, 'Kiran', NULL), (4, 'Sara', 1);

SELECT * FROM Members; SELECT * FROM Teams;
![1000113855](https://github.com/user-attachments/assets/ca4c1cee-db90-4c4d-bc20-8799da51a3a5)
![1000113856](https://github.com/user-attachments/assets/2db8ea1d-ab7e-45e7-bbfa-634d38611ebe)

