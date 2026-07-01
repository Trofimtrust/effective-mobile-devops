# Effective Mobile DevOps Test Task

Тестовое задание для позиции DevOps.

## Используемые технологии

- Python 3.13
- Nginx
- Docker
- Docker Compose

---

## Структура проекта

```
.
├── backend
│   ├── app.py
│   └── Dockerfile
├── nginx
│   └── nginx.conf
├── docker-compose.yml
├── .gitignore
└── README.md
```

---

## Запуск проекта

Клонировать репозиторий:

```bash
git clone https://github.com/<your_username>/effective-mobile-devops.git
cd effective-mobile-devops
```

Запустить контейнеры:

```bash
docker compose up --build
```

После запуска сервис будет доступен по адресу:

```
http://localhost
```

---

## Проверка

Выполнить команду:

```bash
curl http://localhost
```

Ожидаемый результат:

```
Hello from Effective Mobile!
```

Также можно открыть в браузере:

```
http://localhost
```

---

## Архитектура

```
        Client
           │
           ▼
      Nginx (80)
           │
           ▼
 Backend (Python, 8080)
```

- Клиент отправляет HTTP-запрос на порт **80**.
- Nginx принимает запрос и выступает в роли reverse proxy.
- Nginx перенаправляет запрос на backend по имени сервиса Docker Compose (`backend:8080`).
- Backend возвращает ответ:
  ```
  Hello from Effective Mobile!
  ```
- Nginx передает ответ клиенту.

Backend не публикует свои порты наружу и доступен только внутри Docker-сети.

---

## Особенности реализации

- Использован официальный образ **nginx**.
- Backend собирается из собственного **Dockerfile**.
- Backend не имеет открытых портов на хосте.
- Используется отдельная Docker-сеть.
- Конфигурация Nginx вынесена в отдельный файл `nginx.conf`.
- В `proxy_pass` используется имя сервиса Docker Compose, без использования IP-адресов.
- Передаются стандартные заголовки:
  - Host
  - X-Real-IP
  - X-Forwarded-For