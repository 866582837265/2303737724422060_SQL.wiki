SELECT name FROM member1 WHERE EXISTS (SELECT 1 FROM loans WHERE member1.member_id = loans.member_id);

![1000113865](https://github.com/user-attachments/assets/dab08da0-1bfd-49d4-90da-e628e937b948)
