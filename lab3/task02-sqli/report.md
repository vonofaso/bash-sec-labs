# Задание 2. SQL инъекция

1. Сканирование началось с IP **45.155.204.13** **20 ноября 2026 года в 13:05:04 +0300**. User-Agent — `sqlmap/1.7.4#stable (https://sqlmap.org)`. Всего запросов с `sqlmap` — **19**.

   ```bash
   grep "sqlmap" data3/access.log.1 | wc -l
   grep "sqlmap" data3/access.log.1 | awk '{print $1}' | sort -u
   grep "sqlmap" data3/access.log.1 | head -1
   ```

2. Запросов с `UNION` — **6**.

   ```bash
   grep -c "UNION" data3/access.log.1
   ```

3. Финальный запрос направлен к таблице **users**, полям **login** и **pass**:

   ```bash
   grep "UNION" data3/access.log.1 | tail -1 \
     | grep -oE '"GET [^"]+"' | sed 's/%20/ /g'
   ```

   ```text
   GET /login.php?id=-1 UNION SELECT 1,concat(login,0x3a,pass),3 FROM users HTTP/1.1
   ```

   Атакующий пытался получить логины и значения паролей, объединённые через двоеточие (`0x3a`).

4. Сервер возвращал **200**, **404** и **500**: соответственно **3**, **4** и **12** ответов. Ошибки `500` составляют 12 из 19 запросов и указывают на внутренние ошибки при обработке запросов сканера.

   ```bash
   grep "sqlmap" data3/access.log.1 | awk '{print $9}'
   grep "sqlmap" data3/access.log.1 | awk '{print $9}' | grep "500" | wc -l
   ```

По журналу видны проверка параметра `id` кавычкой и попытка извлечения учётных данных из `users` через `UNION SELECT`. Финальный запрос получил `500`; содержимого таблицы в журнале нет.

![SQL-инъекция и финальный UNION-запрос](screenshots/screenshot-01.png)

![Коды ответов сервера и число ошибок 500](screenshots/screenshot-02.png)
