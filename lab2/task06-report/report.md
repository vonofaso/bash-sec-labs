# Задание 6. Скрипт отчёта по аутентификации

`report.sh`:

```bash
#!/usr/bin/env bash
set -euo pipefail
LOG="${1:-data/auth.log}"

echo "===== ОТЧЁТ ПО АУТЕНТИФИКАЦИИ ====="
echo "Дата отчёта: $(date)"
echo "Лог: $LOG"
echo

echo "Всего неудачных входов:"
grep "Failed password" $LOG | wc -l
echo

echo "Всего успешных входов:"
grep "Accepted" $LOG | wc -l
echo

echo "Топ-3 атакующих IP:"
grep "Failed" $LOG | grep -oE 'from [0-9.]+' | awk '{print $2}' | sort | uniq -c | head -3
echo

echo "Успешные входы НЕ с доверенных адресов 192.168.1.*:"
grep -v "192.168.1.[0-255]" $LOG | grep "Accepted"
```

Запуск:

```bash
bash lab2/task06-report/report.sh data/auth.log
```

```text
===== ОТЧЁТ ПО АУТЕНТИФИКАЦИИ =====
Дата отчёта: Thu Dec 3 01:57:07 MSK 2026
Лог: data/auth.log

Всего неудачных входов:
56

Всего успешных входов:
9

Топ-3 атакующих IP:
9 198.51.100.23
47 203.0.113.7

Успешные входы НЕ с доверенных адресов 192.168.1.*:
Nov 19 15:12:03 server sshd[4412]: Accepted password for admin from 198.51.100.23 port 51505 ssh2
```


![Вывод report.sh с аргументом data/auth.log](screenshots/screenshot-14.png)

Вывод report.sh с аргументом data/auth.log.

![Код скрипта в редакторе](screenshots/screenshot-15.png)

Код скрипта в редакторе.
