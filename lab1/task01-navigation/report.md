# Задание 1. Навигация и скрытые файлы

В `app/config/` найден скрытый файл `.env`:

```text
DB_PASSWORD=supersecret123
```

`ls -la app/config/` показывает `.env` и `settings.conf`.

1. `cd ..` — переход на один уровень вверх, `cd ../..` — на два.
2. Размеры в КБ и МБ: `ls -lh`; со скрытыми файлами — `ls -lah`.

![Переходы между каталогами и чтение .env](screenshots/screenshot-02.png)

Переходы между каталогами и чтение .env.

![Список app/config с правами после chmod](screenshots/screenshot-01.png)

Список app/config с правами после chmod.
