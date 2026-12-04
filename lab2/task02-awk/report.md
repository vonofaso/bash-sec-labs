# Задание 2. Обработка колонок в awk

```bash
awk '$9 == 404 {print $1}' data/access.log | sort | uniq -c | sort -rn
```

```text
8 203.0.113.99
```

Все восемь ответов `404` относятся к `203.0.113.99`.

![Выделение колонок и фильтрация по коду 404](screenshots/screenshot-06.png)

![Подсчёт IP среди ответов 404](screenshots/screenshot-07.png)
