# Задание 4. HTTP коды и сканирование

```bash
awk '{print $9}' data/access.log | sort | uniq -c | sort -rn
```

| HTTP-код | Количество |
| --- | ---: |
| 200 | 110 |
| 304 | 11 |
| 404 | 8 |

```bash
awk '$9 == 404 {print $7}' data/access.log | sort | uniq -c | sort -rn
```

| Путь с ответом 404 | Количество |
| --- | ---: |
| /wp-login.php | 1 |
| /server-status | 1 |
| /phpmyadmin | 1 |
| /backup.sql | 1 |
| /admin/config.php | 1 |
| /admin | 1 |
| /.git/config | 1 |
| /.env | 1 |

IP сканера — **203.0.113.99**. Проверка: `grep "/.env" data/access.log`.

С 13:10:05 до 13:17:05 один адрес проверял административные и служебные пути ровно через **60 секунд**. Регулярность и подбор путей указывают на сканирование, а не случайную ошибку ссылки.

![Распределение кодов, пути с 404 и адрес запроса к .env](screenshots/screenshot-11.png)

![Восемь запросов сканера с минутными интервалами](screenshots/screenshot-12.png)

![Повторная выборка запросов с 404](screenshots/screenshot-23.png)
