## Завдання 1

Напишіть SQL запит, який буде відображати таблицю `order_details` та поле `customer_id` з таблиці `orders` відповідно для кожного поля запису з таблиці `order_details`.

Це має бути зроблено за допомогою вкладеного запиту в операторі `SELECT`.

```sql
SELECT
	od.*,
	(
		SELECT o.customer_id
		FROM orders o
		WHERE o.id = od.order_id
	) AS customer_id
FROM order_details od;
```

![Результат вкладеного запиту в SELECT](screenshots/p1_subquery_in_select.png)

## Завдання 2

Напишіть SQL запит, який буде відображати таблицю `order_details`. Відфільтруйте результати так, щоб відповідний запис із таблиці orders виконував умову `shipper_id = 3`.

Це має бути зроблено за допомогою вкладеного запиту в операторі `WHERE`.

```sql
SELECT od.*
FROM order_details od
WHERE
(
	SELECT o.shipper_id
	FROM orders o
	WHERE o.id = od.order_id
) = 3;
```

![Результат вкладеного запиту в WHERE](screenshots/p2_subquery_in_where.png)

## Завдання 3

Напишіть SQL запит, вкладений в операторі `FROM`, який буде обирати рядки з умовою `quantity > 10` з таблиці `order_details`. Для отриманих даних знайдіть середнє значення поля `quantity` — групувати слід за `order_id`.

```sql
SELECT
	od.order_id,
	AVG(od.quantity) AS order_average_quantity
FROM
(
	SELECT od.*
	FROM order_details od
	WHERE od.quantity > 10
) od
GROUP BY od.order_id;
```

![Результат вкладеного запиту в FROM](screenshots/p3_subquery_in_from.png)

## Завдання 4

Розв'яжіть завдання 3, використовуючи оператор `WITH` для створення тимчасової таблиці `temp`. Якщо ваша версія MySQL більш рання, ніж 8.0, створіть цей запит за аналогією до того, як це зроблено в конспекті.

```sql
WITH temp AS
(
	SELECT od.*
	FROM order_details od
	WHERE od.quantity > 10
)
SELECT
	temp.order_id,
	AVG(temp.quantity) AS order_average_quantity
FROM temp
GROUP BY temp.order_id;
```

![Результат CTE (WITH)](screenshots/p4_cte.png)

## Завдання 5

Створіть функцію з двома параметрами, яка буде ділити перший параметр на другий. Обидва параметри та значення, що повертається, повинні мати тип `FLOAT`.

Використайте конструкцію `DROP FUNCTION IF EXISTS`. Застосуйте функцію до атрибута `quantity` таблиці `order_details`. Другим параметром може бути довільне число на ваш розсуд.

```sql
DROP FUNCTION IF EXISTS divide;

DELIMITER //

CREATE FUNCTION divide(a FLOAT, b FLOAT)
RETURNS FLOAT
DETERMINISTIC
NO SQL
BEGIN
	IF b = 0 THEN
		RETURN NULL;
	ELSE
		RETURN a / b;
	END IF;
END //

DELIMITER ;

SELECT
	od.id,
	divide(od.quantity, 1.0) as Q1,
    divide(od.quantity, 2.0) as Q2,
    divide(od.quantity, 3.0) as Q3,
    divide(od.quantity, 4.0) as Q4
FROM order_details od;
```

![Результат функції divide](screenshots/p5_function.png)
