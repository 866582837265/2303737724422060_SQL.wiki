SELECT name FROM member1 WHERE member_id IN (SELECT member_id FROM loans WHERE return_date IS NULL);
![1000113863](https://github.com/user-attachments/assets/3fdabdc6-90b3-4f53-882a-272b49300838)
