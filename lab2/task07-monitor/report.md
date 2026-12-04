# Задание 7. Живой мониторинг журнала

```bash
tail -f data/auth.log | grep --line-buffered "Failed"
```

После добавления тестовых строк с адресом `10.9.9.9` новая `Failed password` появилась, а `Accepted password` — нет: фильтр пропускает только строки с `Failed`. `--line-buffered` обеспечивает построчный вывод.

Дежурная смена SOC может так наблюдать за неудачными входами по мере появления записей.


![Добавление тестового события и его появление в tail -f](screenshots/screenshot-16.png)

Добавление тестового события и его появление в tail -f.

![Фильтр выводит Failed и пропускает Accepted](screenshots/screenshot-17.png)

Фильтр выводит Failed и пропускает Accepted.
