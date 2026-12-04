# Задание 4. Поиск файлов

Поиск логов:

```bash
find practice_tree -name "*.log"
```

```text
practice_tree/app/logs/app.log
```

Поиск SUID, первые пять строк:

```bash
find /usr/bin -perm -4000 2>/dev/null | head
```

```text
/usr/bin/top
/usr/bin/atq
/usr/bin/crontab
/usr/bin/atrm
/usr/bin/newgrp
```

Атакующий ищет SUID-программы, чтобы проверить возможность выполнения кода с правами их владельца.

![Поиск логов, каталогов, недавно изменённых объектов и SUID](screenshots/screenshot-03.png)

Поиск логов, каталогов, недавно изменённых объектов и SUID.
