# Задание 1. Ротированные логи

Топ IP по трём файлам журнала:

```bash
{ cat data3/access.log data3/access.log.1; gzcat data3/access.log.2.gz; } \
  | awk '{print $1}' | sort | uniq -c | sort -rn | head
```

| IP | Запросов |
| --- | ---: |
| 45.155.204.13 | 31 |
| 10.0.0.8 | 30 |
| 10.0.0.5 | 23 |
| 172.16.0.20 | 20 |
| 192.168.1.40 | 14 |
| 192.168.1.22 | 12 |
| 192.168.1.15 | 9 |
| 103.75.190.28 | 1 |

1. Всего запросов — **140**:

   ```bash
   { cat data3/access.log data3/access.log.1; gzcat data3/access.log.2.gz; } \
     | wc -l
   ```

2. Лидирует **45.155.204.13** — **31 запрос**.

3. В первых трёх запросах лидера указаны User-Agent **`Mozilla/5.0`** и **`curl/7.81.0`**:

   ```bash
   { cat data3/access.log data3/access.log.1; gzcat data3/access.log.2.gz; } \
     | grep "45.155.204.13" | head -3
   ```

   Адрес отправляет `POST /upload.php`, обращается к `/uploads/shell.php` и передаёт параметр `cmd` этому файлу. Такие обращения характерны для использования веб-шелла.

![Просмотр ротированных логов, подсчёт запросов и проверка активности лидера](screenshots/screenshot-01.png)
