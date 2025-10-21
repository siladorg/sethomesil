# HomePlugin for Spigot 1.21.8

Команди: `/sethome` та `/home`. Дані — у `config.yml` по UUID.

## Швидкий старт локально
```bash
# Потрібні JDK 17+ та Maven
mvn package
# JAR з'явиться у target/homeplugin-1.0.0.jar
```

## GitHub Actions (щоб отримати JAR без локального налаштування)
1. Створи новий приватний репозиторій на GitHub.
2. Завантаж вміст цієї папки.
3. Відкрий вкладку **Actions** → запусти workflow **Build HomePlugin (Spigot 1.21.8)**.
4. Після завершення відкрий **Artifacts** → завантаж **homeplugin-jar** → всередині буде `homeplugin-1.0.0.jar`.

## Сумісність
- `api-version: '1.21'` — для Spigot 1.21.8.
- Залежність: `org.spigotmc:spigot-api:1.21.10-R0.1-SNAPSHOT` (scope provided) — на сервер JAR не вбудовується.

## Права
- `home.sethome` — дозволяє `/sethome`
- `home.use` — дозволяє `/home`
