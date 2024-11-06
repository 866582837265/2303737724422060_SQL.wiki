SELECT book_title, SUM(sale_amount) AS total_amount FROM BookSales GROUP BY book_title HAVING SUM(sale_amount) > 10;
![1000113862](https://github.com/user-attachments/assets/fadd3891-0742-4336-925c-f0be2284c9bd)
