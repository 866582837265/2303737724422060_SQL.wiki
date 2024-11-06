SELECT name FROM member1 WHERE member_id = ANY (SELECT member_id FROM loans WHERE loan_date IS NOT NULL);
![1000113864](https://github.com/user-attachments/assets/d034eb71-adaf-460b-8e2e-dafd9b7981a5)
