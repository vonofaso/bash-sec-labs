# Задание 5. Поиск в журнале SSH

Неудачных парольных входов — **56**, успешных — **9**.

```bash
grep "Failed password" data/auth.log | wc -l
grep "Accepted password" data/auth.log | wc -l
```

Неудачные попытки относятся к именам **root** и **admin**. Число попыток по каждому имени:

```bash
grep "Failed password" data/auth.log |
  sed -E 's/.*Failed password for (invalid user )?([^ ]+) from .*/\2/' |
  sort | uniq -c
```

```text
9 admin
47 root
```

![Подсчёт входов и поиск попыток с именем root](screenshots/screenshot-04.png)

Подсчёт входов и поиск попыток с именем root.
