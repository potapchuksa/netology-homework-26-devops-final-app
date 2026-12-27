# Тестовое приложение итоговой работы. Потапчук Сергей.

Nginx отдаёт статическую страницу `index.html`.

Сборка образа:

```bash
docker build -t vezhlivec/diplom-nginx:latest .
```

Запуск:

```bash
docker run --rm -p 8080:80 vezhlivec/diplom-nginx:latest
```

Страница откроется по адресу http://localhost:8080.
